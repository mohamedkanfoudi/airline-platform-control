# Roadmap — Airline Operations Data Platform

## Delivery strategy: working product early, hardening continuously

The goal is a credible end-to-end airline data product, not completion of every possible Kafka failure scenario before analytics begins.

**Primary analytical platform: Microsoft Fabric (OneLake Lakehouse, PySpark/SQL notebooks, pipelines and Power BI).** PostgreSQL + Debezium + Redpanda remain the local operational CDC engineering environment.

Deliver a thin, working Fabric vertical slice early using historical batch data. Then connect the synthetic CDC stream through a separately validated ingestion bridge. Advanced streaming, security, performance and DR scenarios continue after the first analytical product exists.

## Accelerated execution path

### Workstream A — finish the minimum operational proof in parallel
Complete only the essential local capabilities:
1. Deterministic flight command path: update flight, append flight_events and insert outbox_events in one PostgreSQL transaction.
2. Deterministic CQRS projection rebuild from flight_events.
3. Version-controlled Debezium connector configuration and registration script.
4. Focused integration test for CDC delivery, duplicate delivery and restart.
5. Rollback/atomicity tests are deferred to a later hardening pass; do not block the immediate milestone on them.

This workstream does not block the Fabric batch MVP. Do not wait for full event-time/watermark, skew, multi-tenant or DR scenarios.

### Workstream B — Fabric batch MVP (Bronze/Silver completed; Gold next)
1. [COMPLETED] Validate and profile the BTS January 2026 file and OurAirports CSV snapshots.
2. Define source contracts, business keys, date handling, null/duplicate policies and airport-code mapping.
3. [COMPLETED for the initial slice] Land the six source datasets into OneLake Bronze.
4. [COMPLETED for the initial slice] Build and validate six Silver Delta datasets with Fabric PySpark; preserve and flag unmatched PBI airport references.
5. NEXT: Validate the dbt adapter/runtime against the active Fabric tenant; record the supported execution target and cost.
6. Build dbt staging/intermediate models and Gold facts/dimensions with documented grain, tests, docs and lineage.
7. Add reconciliation, data-quality checks and rerunnable ingestion.
8. Publish a Power BI semantic model and concise airline operations dashboard.

The first analytical product is deliberately batch-first. It demonstrates Fabric value without making a fragile local Kafka-to-cloud bridge a prerequisite.

### Workstream C — operational CDC into Fabric
1. Compare supported ingestion options for the existing CDC stream.
2. Validate one option with a small proof of concept, including authentication, schema, ordering, checkpointing, replay and cost.
3. Land CDC data in Bronze and preserve source metadata.
4. Reconcile CDC-derived operational data with PostgreSQL.
5. Only then expand to streaming/event-time and late-event behavior.

Do not assume Redpanda can connect directly to a Fabric Eventstream or that a particular bridge is available in the user's tenant. Verify before choosing.

### Workstream D — engineering hardening and portfolio finish
- dbt CI: compile, test, documentation/manifest artifacts and environment-aware deployment.
- CI/CD and repeatable integration tests.
- Schema compatibility and data contracts.
- Tenant-aware security, least privilege, masking and retention.
- Freshness/completeness/correctness SLOs and alerting.
- Performance, concurrency and cost benchmarks.
- Terraform for supported Azure resources and documented Fabric deployment limitations.
- Backup/restore, rollback and measured RPO/RTO.
- Architecture, benchmark and incident case studies.

## Workstreams
1. **Operational event platform:** PostgreSQL, transactional outbox, Debezium CDC, event sourcing, CQRS and replay.
2. **Fabric analytical platform:** OneLake, Lakehouse, Bronze/Silver, dbt-managed SQL Gold models, semantic model and Power BI.
3. **Historical ingestion:** BTS monthly performance data and OurAirports dimensions; NOAA weather remains optional.
4. **Streaming correctness:** event time, watermarks, state, ordering, checkpointing, backpressure and recovery.
5. **Governance/security:** contracts, tenant isolation, least privilege, sensitive data controls, audit and retention.
6. **Reliability/performance:** data-product SLOs, observability, reconciliation, Spark tuning, concurrency and cost.
7. **Delivery/recovery:** CI/CD, environment promotion, Terraform, rollback, backup and disaster recovery.

## Architecture guardrails
- Fabric is the selected primary analytical platform; do not run Databricks and Fabric redundantly for the same workload.
- dbt owns SQL analytics modelling; Fabric ingestion/PySpark owns raw landing and distributed preparation. Validate the adapter/runtime before implementation.
- Keep the local CDC stack for operational event engineering; Fabric is the analytical destination.
- Choose the CDC-to-Fabric bridge only after a compatibility and cost spike.
- BTS is US domestic reporting-carrier on-time performance, not global flight tracking.
- OurAirports is reference data and must be quality-checked.
- NOAA METAR/TAF is optional enrichment; snapshot API responses if historical analysis is needed.
- Synthetic operational data must remain clearly distinguished from historical BTS facts.
- Do not claim global exactly-once across independent systems.
- Use aggregate sequence/version for ordering, not timestamps alone.
- Cloud spend requires an explicit estimate and approval.

See COMMIT_PLAN.md for stable planning IDs and acceptance criteria. The accelerated execution path above intentionally changes the order in which some existing commit IDs are delivered.


## Status update — 2026-12-29

### Workstream B — Fabric batch analytics
- [COMPLETED for BTS January 2026 slice] Bronze and Silver ingestion/preparation.
- [COMPLETED for current slice] dbt staging, dimensions, flight fact and monthly airline/airport marts.
- [COMPLETED for current slice] All six committed singular dbt tests passed in the Fabric-managed dbt job (user-confirmed).
- [DEFERRED] Power BI semantic model/report. Preserve the current fact-and-dimension-only design decision for when this work resumes; monthly marts remain excluded from the first report.
- NEXT ACTIVE: complete the local operational proof (transactional command path, deterministic projection rebuild, connector setup automation and focused CDC integration test; rollback/atomicity tests remain deferred).
- After the local proof: evaluate a secure, supported and costed CDC-to-Fabric bridge; resume Power BI later, then continue dbt docs/lineage, CI quality gates and broader multi-month validation.

The dbt project is connected to GitHub at the implementation repository root. Edit dbt files in the local VS Code checkout, push to GitHub, then run the connected project in Fabric. The January 2026 validation does not establish multi-month key uniqueness or production deployment readiness.

### Power BI modelling decision and deferral — 2026-12-29
When resumed, the first Power BI report should use the dimensional star schema: `fact_flight_performance` plus `dim_date`, `dim_carrier` and `dim_airport`. Do not include `mart_airline_monthly_performance` or `mart_airport_monthly_performance` in that semantic model. The marts remain valid, tested Gold artifacts. This is a consumption-scope decision, not a request to remove them. Power BI work is now postponed; the next active workstream is completion of the local operational proof. The current source slice covers January 2026 only.
