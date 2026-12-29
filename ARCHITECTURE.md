# Architecture Baseline — 0.2

## Decision summary
- **Primary analytical platform:** Microsoft Fabric Lakehouse on OneLake.
- **Operational source and CDC engineering:** synthetic PostgreSQL + transactional outbox + Debezium + local Redpanda + Python consumer.
- **Historical analytics sources:** BTS Reporting Carrier On-Time Performance and OurAirports.
- **Consumption:** Power BI semantic model and airline operations dashboard.
- **NOAA METAR/TAF:** optional later enrichment, not an MVP dependency.

The local CDC stack is not being replaced by Fabric. It provides the operational event source and failure-engineering environment; Fabric is the analytical destination.

## Business capabilities
- Analyze historical flight punctuality, cancellations, diversions and delay causes.
- Enrich flight analysis with airport reference data.
- Maintain a synthetic operational flight system whose changes are captured through CDC.
- Preserve event history and derive current-state read models.
- Publish governed Bronze, Silver and Gold analytical data products.
- Demonstrate backfill/live-CDC coexistence, correctness, governance and recovery.

## Logical architecture

### Operational engineering path
1. Synthetic PostgreSQL application owns flight state.
2. A business command transaction updates the flight aggregate, appends flight_events and writes outbox_events atomically.
3. Debezium captures outbox changes from PostgreSQL logical replication.
4. Redpanda provides local Kafka-compatible transport for development and failure drills.
5. Python consumer applies events idempotently to a CQRS projection and records processing outcomes.

### Analytical batch path — first Fabric vertical slice
1. BTS monthly on-time CSV and OurAirports reference snapshots are landed immutably in OneLake Bronze with ingestion metadata.
2. Fabric ingestion/PySpark validates schemas, normalizes fields, handles source parsing and quarantines invalid records into Silver.
3. dbt owns SQL-based staging, intermediate and dimensional/fact modelling after the selected adapter/runtime passes a compatibility spike.
4. Gold contains documented flight-performance facts and airport dimensions with explicit grain and business definitions.
5. Power BI semantic model and dashboard consume approved Gold products.
6. Reconciliation and data-quality checks gate promotion.

### Operational CDC-to-Fabric integration path — next active milestone
1. Keep PostgreSQL → Debezium → Redpanda → Python as the operational event source and local reliability testbed.
2. Prove a supported, secure bridge from the CDC producer/broker into Fabric Eventstream. Do not assume Fabric can reach the developer's localhost Redpanda broker.
3. Route operational flight-status events to an Eventhouse/KQL database for event-time analysis, status-transition timelines, event freshness, delay/disruption monitoring and real-time dashboards.
4. Retain/reconcile curated analytical snapshots in the Lakehouse where historical BI and dbt models require them; do not duplicate the BTS historical fact in Eventhouse.
5. Validate event schema, sequence/version ordering, event-time vs ingestion-time, checkpoint/replay, duplicate handling, retention and capacity consumption before productionizing.

The next task is a compatibility spike, not an assumption that Eventstream/Eventhouse must be provisioned. The first candidate to validate is a small relay on the local Docker network that consumes Redpanda and pushes to a Fabric Eventstream custom Kafka endpoint, then routes raw semi-structured events to Eventhouse. If supported, Eventhouse OneLake availability can expose the KQL data as Delta for Fabric notebooks/Lakehouse. Do not assume direct Eventstream-to-Lakehouse raw CDC landing: Microsoft's documentation warns that schema changes can cause lost columns or records and does not recommend that destination for streaming database CDC. Compare tenant availability, authentication, network reachability, event ordering, checkpoint/replay, retention and cost. No paid capacity or cloud resource is approved without an estimate and explicit user approval.

## Data sources and semantics
- BTS is historical US domestic reporting-carrier on-time performance, not global flight tracking.
- OurAirports provides airport/runway/country/region reference data; quality is not guaranteed.
- NOAA weather is optional; API history is limited, so persist snapshots if historical analysis is required.
- Synthetic PostgreSQL operational events are not real airline operational records and must not be mixed indistinguishably with BTS facts. Label them clearly in Eventhouse dashboards and any Power BI model.
- Do not join weather to flights without documented time-window, station/airport mapping and timezone rules.

## Correctness and operational guardrails
- Do not claim end-to-end exactly-once across independent systems. Use at-least-once delivery, idempotency, replay and reconciliation.
- Distinguish event time, source commit time, broker time and ingestion time.
- Use aggregate sequence/version for ordering, not wall-clock timestamps alone.
- Preserve raw source payloads and ingestion metadata for audit/reprocessing.
- Validate source keys and uniqueness before selecting primary keys.
- Keep secrets and bulk raw data out of Git.
- No cloud resource or paid Fabric capacity is provisioned without an explicit cost estimate and approval.

## Technology selection
- Local: Docker Compose, PostgreSQL, Debezium, Redpanda, Python and Pytest.
- Analytics: Microsoft Fabric Lakehouse / OneLake, PySpark for ingestion/preparation, dbt for governed SQL modelling after adapter validation, Fabric pipelines where useful, Power BI.
- IaC/CI: GitHub Actions and Terraform for supported Azure resources; document Fabric artifacts that are not fully manageable through the selected IaC path.
- dbt is selected for modular SQL analytics engineering (models, tests, docs and lineage); it complements rather than replaces Fabric ingestion/PySpark. Adapter/runtime compatibility is a mandatory spike before implementation.
- Avoid adding Databricks or another orchestrator; do not duplicate compute platforms for the same workload.

## Remaining technical decisions
- Exact Fabric ingestion bridge for CDC.
- Fabric workspace/capacity and deployment model, subject to tenant capabilities and budget.
- BTS target history window beyond the initial January 2026 validation slice.
- Data contract and schema compatibility mechanism.
- Weather-to-flight matching policy if NOAA is added.
- Dev/Test/Prod identity and deployment model.
