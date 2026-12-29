# Roadmap — Airline Operations Data Platform

## Delivery strategy: working product early, hardening continuously

The goal is a credible end-to-end airline data product, not completion of every possible Kafka failure scenario before analytics begins.

**Primary analytical platform: Microsoft Fabric (OneLake Lakehouse, PySpark/SQL notebooks, pipelines and Power BI).** PostgreSQL + Debezium + Redpanda remain the local operational CDC engineering environment.

The initial Fabric batch slice is already implemented through dbt Gold for BTS January 2026. The current execution priority is now to connect the synthetic PostgreSQL/Debezium/Redpanda CDC stream to Fabric through a separately validated bridge. Expand historical BTS months after the CDC path is flowing. Power BI is postponed.

## Accelerated execution path

### Workstream A — local CDC source foundation (baseline exercised; remaining work deferred)
The current local source-to-consumer foundation is implemented and locally exercised: PostgreSQL outbox schema, Debezium connector, Redpanda transport, Python consumer, aggregate-version validation, database-backed idempotency, retries, dead-letter/replay and seven passing consumer unit tests.

Remaining local tasks are not automatic blockers to starting C061:
1. Complete a reusable transactional business command API that writes the flight aggregate, flight_events and outbox_events in one PostgreSQL transaction.
2. Implement deterministic CQRS projection rebuild from flight_events.
3. Commit reproducible Debezium connector registration/configuration.
4. Add connector outage/restart and focused end-to-end integration validation when it directly supports the Fabric bridge.

Rollback/atomicity failure-injection tests and broad hardening are deferred. The business writes must still be transactionally correct; deferring tests does not permit partial writes. Do not block CDC bridge compatibility work on unrelated local hardening.

### Workstream B — Fabric batch baseline (January 2026 slice complete; expansion deferred)
1. [COMPLETED] Profile the BTS January 2026 file and OurAirports snapshots.
2. [COMPLETED for the current slice] Record source contracts, candidate key, date handling and airport-reference exception behavior.
3. [COMPLETED for the initial slice] Land six datasets into OneLake Bronze.
4. [COMPLETED for the initial slice] Build six Silver Delta datasets and retain/flag unmatched PBI airport references.
5. [COMPLETED for current scope] Validate the Fabric-managed dbt Lakehouse execution path.
6. [COMPLETED for January 2026] Build staging models, dimensions, flight fact, two monthly marts and execute all six singular tests (user-confirmed).
7. [DEFERRED until CDC is flowing] Add further BTS months using immutable monthly landing and restartable loading; revalidate the candidate flight key across months before changing dbt incremental behavior.
8. [DEFERRED] Publish the Power BI semantic model and report.

The current Gold and dbt test baseline is valid for BTS January 2026 only. Multi-month uniqueness, incremental behavior and multi-month reconciliation are not yet proven.

### Workstream C — operational CDC into Fabric (NEXT ACTIVE)
1. C061: inspect tenant-supported ingress options and select a secure, supported and costed route from local Redpanda to Fabric.
2. Prove network reachability, authentication, event envelope/schema, key/partition ordering, checkpointing, duplicate handling and replay.
3. Implement the selected bridge and append-only raw CDC landing in OneLake, preserving source metadata.
4. Build idempotent canonical event processing and reconcile bounded event windows/latest aggregate versions against PostgreSQL.
5. Only after the raw/canonical path is proven, build event-history/current-state analytical models.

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


## Current execution decision — 2026-12-29 (authoritative)

1. **NEXT: CDC-to-Fabric integration.** Start with C061, a compatibility spike for a supported tenant-available ingress path. Do not assume local Redpanda is directly reachable by Fabric. Compare only viable options and prove authentication, event schema, ordering, checkpoint/replay, network reachability and cost before selecting one.
2. Implement a thin end-to-end path from the existing PostgreSQL outbox → Debezium → Redpanda → selected bridge → Fabric raw landing. Preserve the original event envelope and source metadata. Keep synthetic operational events separate from BTS facts.
3. Add idempotent canonical processing and reconciliation against PostgreSQL. Do not claim global exactly-once; use stable event IDs, aggregate versions, checkpoints and replay.
4. **NEXT AFTER CDC: historical BTS month expansion.** Add a monthly manifest and immutable landing, load additional months idempotently, validate the five-column candidate flight key across all months, then update Silver and dbt models to support multiple months/incremental inserts.
5. **Power BI remains deferred** until the CDC path and expanded historical data are stable.
6. Rollback/atomicity failure-injection tests, advanced streaming, NOAA, security/DR, CI/CD and broad performance hardening remain deferred. Essential schema, event-contract and reconciliation checks are still required for the CDC integration.

### Verified Fabric/dbt baseline
- Lakehouse: `airline_lakehouse` in `My workspace`; no F2 capacity or additional paid resource approved.
- Bronze/Silver initial slice: BTS January 2026 plus five OurAirports datasets, 715,229 rows total.
- dbt staging, dimensions, flight fact, airline/airport monthly marts and all six singular tests were successfully run in Fabric (user-confirmed).
- January fact: 544,003 rows and 544,003 distinct candidate keys. Five-column uniqueness is **not** yet proven across multiple months.
- C034/C035 remain partial for full immutable/restartable ingestion and complete quarantine/contracts. C038, C057 and C058 are verified for the current Fabric scope; C059 is verified for January 2026 only; C060 is not started.
- Power BI model decision is unchanged for later: use `fact_flight_performance`, `dim_date`, `dim_carrier`, `dim_airport`; exclude the monthly marts from the first report.

### Work deliberately not on the critical path
- Completing the full local command API and deterministic projection rebuild is not a prerequisite to start the CDC bridge unless inspection proves a dependency.
- Dedicated rollback/atomicity and other failure-injection suites remain deferred. Do not confuse this with skipping essential correctness/reconciliation checks.
- No paid Fabric capacity, Eventhouse, Eventstream or Azure bridge resource may be provisioned without a cost estimate and explicit user approval.

