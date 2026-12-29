# Project State

**As of:** 2026-12-29  
**Status:** Local CDC source/consumer foundation exercised; Fabric Bronze/Silver and dbt Gold validated for BTS January 2026; next active milestone is CDC-to-Fabric integration. Power BI and historical multi-month expansion are deferred until CDC is flowing.

## Repositories and source-of-truth split
- **Control / project memory:** https://github.com/mohamedkanfoudi/airline-platform-control
- **Implementation / executable source:** https://github.com/mohamedkanfoudi/airline-operations-data-platform
- Control repository owns architecture, decisions, roadmap, commit plan, current status and session history.
- Implementation repository owns code, SQL, dbt models/tests, Fabric notebook exports and implementation runbooks.
- Keep both repositories synchronized whenever a material status, architecture or priority changes. Never claim a code change from a documentation-only update.

## Current priority and delivery order
1. **CDC-to-Fabric bridge compatibility spike (C061).** Inspect the existing local PostgreSQL → Debezium → Redpanda path and the user's actual Fabric tenant capabilities. Compare supported ingress options; prove authentication, network reachability, event format, ordering, checkpoint/replay and estimated cost. No direct Redpanda-to-Fabric connection is assumed.
2. Implement a thin bridge and raw event landing in OneLake, preserving the original event envelope and source metadata.
3. Build idempotent canonical processing and reconcile event counts/state with PostgreSQL. Use event ID and aggregate version; do not claim global exactly-once.
4. **After CDC is flowing:** add more BTS months through a monthly manifest and immutable, restartable loader. Revalidate the five-column flight key across months before changing dbt incremental behavior.
5. Resume Power BI only after the CDC path and expanded historical dataset are stable.
6. Later: full command API/projection rebuild, broad failure-injection tests, advanced streaming, dbt CI, security, SLOs, performance, cost optimization and DR as prioritized.

## Implemented local CDC foundation
- Docker Compose baseline: PostgreSQL 16, Redpanda Kafka API and Debezium Connect 2.7.
- Operational schema/migrations cover flights, flight_events, outbox_events, flight_status_projection, processed-event idempotency and dead-letter/replay tracking.
- Debezium PostgreSQL outbox connector was configured and exercised locally.
- Python consumer decodes Debezium envelopes, validates aggregate versions, applies projection updates with a PostgreSQL idempotency ledger and commits Kafka offsets after database processing.
- Persistent failure tracking, bounded retry, dead-letter storage, replay utility, stale replay-claim recovery and an operational runbook are present.
- Seven consumer unit tests passed; Python compilation succeeded.
- Latest verified local CDC implementation milestone recorded in the control log: `f73bb66d6f55f33e93bc2088145a8d1f966529da`.

### Locally validated behavior
- PostgreSQL logical WAL enabled; Docker Compose services healthy.
- Outbox events reached local Redpanda through Debezium.
- FlightCreated v1 and FlightStatusChanged lifecycle events were applied to the CQRS projection.
- Duplicate delivery returned DUPLICATE without changing the projection.
- A version-gap event caused transaction rollback.
- Poison message reached five persisted attempts and was dead-lettered.
- Valid replay was published and applied; already-published replay was refused.
- Stale replay claim was recovered.
- These are local validations only; they do not prove cloud integration, connector outage recovery, or a complete transactional business command API.

## Fabric baseline — verified for the current January 2026 slice
- Workspace: `My workspace`; Lakehouse: `airline_lakehouse`. No F2 capacity, Warehouse or additional paid resource is approved.
- Fabric notebooks: `nb_01_bronze_ingestion` and `nb_02_silver_quality` under `fabric/notebooks/`.
- Bronze and Silver contain BTS January 2026 plus five OurAirports datasets: airports 86,602; frequencies 30,427; countries 249; regions 3,989; runways 49,959; BTS 544,003. Total 715,229 rows.
- Silver retains and flags unmatched PBI airport references (3,108 origin and 3,109 destination occurrences).
- dbt project is at the implementation repository root and connected to the Fabric-managed dbt job through GitHub.
- Staging: `stg_bts_ontime`, `stg_airports`.
- Dimensions: `dim_date` (31), `dim_carrier` (14), `dim_airport` (86,603).
- Fact: `fact_flight_performance` (544,003 rows; 544,003 distinct five-column candidate keys for January).
- Marts: `mart_airline_monthly_performance`, `mart_airport_monthly_performance`.
- All six singular dbt tests passed in Fabric (user-confirmed): airline/airport monthly-grain uniqueness, KPI consistency and reconciliation to the fact.
- All metrics and uniqueness claims above are scoped to January 2026. Multi-month uniqueness and incremental behavior are unproven.

## Remaining / not yet verified
- CDC-to-Fabric transport/bridge and OneLake raw event landing.
- Fabric-side CDC canonicalization, replay/idempotency and PostgreSQL reconciliation.
- C034/C035 completion criteria: immutable versioned landing/checksum/rerun controls; complete quarantine and automated contract gates.
- BTS monthly manifest/loader (C026–C027) and multi-month key validation.
- Full transactional business command path and deterministic CQRS projection rebuild.
- Reproducible connector registration/configuration committed to Git and dedicated connector outage/restart validation.
- Power BI semantic model/report (deferred).
- dbt CI/environment promotion (C060), broader integration tests, security, SLOs, performance and DR.

## Deferred decisions
- Power BI is postponed, not cancelled.
- Rollback/atomicity failure-injection tests and other broad hardening are postponed; essential CDC contract and reconciliation checks remain mandatory.
- NOAA is optional and deferred.
- Do not provision paid Fabric capacity, Eventstream/Eventhouse or Azure bridge resources without an explicit cost estimate and user approval.
- Keep synthetic operational CDC data clearly distinguished from historical BTS reporting data.
- Do not claim global exactly-once across PostgreSQL, broker and Fabric.

## Resume instructions
At the start of the next session:
1. Read this file and the control repository `ROADMAP.md`, `COMMIT_PLAN.md`, `ARCHITECTURE.md` and `CDC_FABRIC_INTEGRATION.md`.
2. Inspect the implementation repository's `docker-compose.yml`, Debezium/outbox migrations, consumer, Fabric notebooks and `fabric/docs/CDC_TO_FABRIC_PLAN.md`.
3. Start with C061 only: establish the tenant-supported ingress options and select a small proof. Do not start BTS month expansion or Power BI first.
4. Confirm actual Fabric tenant capabilities and cost before provisioning anything.
5. Update both repositories with evidence after each meaningful milestone.
