# Architecture Baseline — Draft 0.1

## Business capabilities
- Analyze historical flight punctuality, cancellations, diversions and delay causes.
- Enrich flight/airport analysis with airport reference data and weather observations.
- Maintain a synthetic operational flight system whose changes are captured through CDC.
- Preserve event history and derive current-state read models.
- Demonstrate backfill/live-CDC coexistence, correctness, governance and recovery.

## Logical flow
1. External historical source: BTS monthly CSV archives.
2. Reference source: OurAirports CSV snapshots.
3. Weather source: NOAA METAR/TAF API (best-effort enrichment, not a hard dependency).
4. Operational source: synthetic PostgreSQL application.
5. CDC/event transport: Debezium plus a Kafka-compatible transport to be selected after cost and compatibility validation.
6. Landing: immutable raw files/events with source metadata.
7. Processing: streaming and batch transformations, with explicit event-time and replay semantics.
8. Curated data: conformed flight, airport, weather and event-history models.
9. Consumption: SQL/semantic model/Power BI only after core data correctness is established.
10. Operations: contracts, tests, observability, SLOs, security and runbooks.

## Architectural guardrails
- Do not assume end-to-end exactly-once across independent systems. Design idempotency, replay and reconciliation.
- Distinguish source event time, source commit time, broker time and ingestion time.
- Keep raw source payloads and ingestion metadata for audit/reprocessing.
- Keep BTS historical facts distinct from synthetic live operational events; do not imply that synthetic records are real BTS events.
- Do not join weather to flights without documented time-window, station/airport mapping and timezone rules.
- Treat schema registry/compatibility as an explicit decision, not an assumed feature of every transport.
- Choose Databricks/Fabric/cloud components only after a capability, compatibility and cost decision record.

## Decisions still open
- Azure Event Hubs Kafka endpoint versus local Kafka/Redpanda for development.
- Databricks versus Fabric execution for each processing layer.
- Cloud deployment topology and region.
- Data contract technology and schema registry.
- Exact historical BTS period and sample size.
- Whether NOAA remains in MVP or is deferred.
