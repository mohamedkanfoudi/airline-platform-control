# Project State

**As of:** 2026-12-28  
**Status:** Local CDC/event consumer foundation implemented and exercised; Fabric Bronze/Silver batch MVP completed; Gold/dbt/Power BI remain  
**Cloud budget:** approximately USD 180 available/targeted; no new cloud resources are approved by this state update

## Repositories
- Control: https://github.com/mohamedkanfoudi/airline-platform-control
- Implementation: https://github.com/mohamedkanfoudi/airline-operations-data-platform (public)

## Implemented in the implementation repository
- Docker Compose baseline: PostgreSQL 16, Redpanda Kafka API and Debezium Connect 2.7.
- Operational schema: flights, flight_events, outbox_events and flight_status_projection.
- Debezium outbox connector configured and exercised locally.
- Python CDC consumer with Debezium envelope decoding, aggregate-version checks, database-backed idempotency and post-DB-commit crash failpoint.
- Persistent consumer failure tracking, dead-letter storage, bounded retry and replay.
- Stale replay-claim recovery and operational dead-letter runbook.
- Seven consumer unit tests.
- Latest verified implementation milestone: f73bb66d6f55f33e93bc2088145a8d1f966529da.

## Locally validated with execution evidence
- PostgreSQL logical WAL enabled; Docker Compose services healthy.
- Outbox events reached Redpanda through Debezium.
- FlightCreated v1 and FlightStatusChanged events were applied to the CQRS projection.
- Duplicate delivery returned DUPLICATE without changing the projection.
- Version-gap event caused a transaction rollback.
- Poison message reached five persisted attempts and was dead-lettered.
- Valid replay was published and applied; already-published replay was refused.
- Stale replay claim was recovered under the configured threshold.
- Seven unit tests passed; Python compilation succeeded.

These results prove the tested local paths only. They do not prove a complete transactional business command API, deterministic projection rebuild, connector outage recovery or cloud deployment.

## Data already staged locally
The local data folder contains OurAirports CSV snapshots (airports, runways, countries, regions and airport frequencies) and a BTS January 2026 on-time CSV. The files are outside Git. Their presence is not equivalent to complete source profiling, quality acceptance or a restartable loader.

## Target architecture
- Operational/CDC engineering: PostgreSQL + Debezium + local Redpanda + Python.
- Primary analytical platform: Microsoft Fabric Lakehouse / OneLake.
- Transformations: Fabric ingestion/PySpark for Bronze and Silver preparation; dbt for modular SQL-based Gold modelling after adapter/runtime compatibility validation.
- Consumption: Power BI semantic model and airline operations dashboard.
- Batch historical data is the first Fabric vertical slice.
- CDC-to-Fabric integration follows after a compatibility spike; do not assume direct Redpanda/Eventstream compatibility.
- NOAA weather remains optional and deferred until the core analytical product works.

## Not yet implemented or verified
- Deterministic business command path that atomically updates flight, event-store and outbox tables.
- Deterministic projection rebuild from the event store.
- Reproducible connector configuration/registration script.
- Automated PostgreSQL consumer integration tests and GitHub Actions CI.
- Full BTS/OurAirports profiling and restartable ingestion.
- Fabric Lakehouse, Bronze/Silver, dbt models/tests/docs and Power BI semantic model.
- CDC-to-Fabric bridge.
- Streaming event-time/watermark scenarios, multi-tenant security, SLO monitoring, performance benchmarks and DR.
- No Fabric/Azure resources are provisioned by this project-state update.

## Accelerated delivery order
1. Correct and synchronize repository documentation (in progress).
2. Start the Fabric batch MVP now in parallel: BTS + OurAirports profiling, OneLake Bronze/Silver, then a dbt adapter/runtime compatibility spike and dbt Gold models/tests.
3. In parallel, finish the remaining local proof: transactional command path, projection rebuild, connector setup automation and focused integration tests.
4. Publish a Power BI semantic model and a small set of meaningful airline operations measures.
5. Integrate the synthetic CDC stream into Fabric after the batch MVP, using a separately validated, cost-aware ingestion path.
6. Return to advanced streaming, schema evolution, multi-tenancy, SLOs, performance, CI/CD and DR as incremental hardening.

## Guardrails
- Do not claim global exactly-once across independent systems.
- Use aggregate version/sequence for ordering, not timestamps alone.
- Keep raw datasets, .env files and secrets out of Git.
- Do not provision paid cloud capacity/resources without a cost estimate and explicit approval.
- Do not mark a capability complete without reproducible evidence.


## Fabric batch MVP progress — 2026-12-27

The first Fabric batch vertical slice has now been implemented in the user's 60-day Fabric trial workspace, using the existing `airline_lakehouse` in `My workspace`. No additional capacity or Azure resource was created by this work.

### Completed and verified
- Created the Fabric Lakehouse `airline_lakehouse`.
- Landed six CSV datasets into OneLake Bronze: BTS January 2026 and five OurAirports reference datasets.
- Bronze row counts: BTS 544,003; airports 86,602; airport_frequencies 30,427; countries 249; regions 3,989; runways 49,959.
- Built Silver PySpark transformations and corrected BTS source date parsing using the actual source timestamp format.
- Evaluated candidate business keys. The five-column candidate `flight_date + carrier + flight_number + origin + destination` was complete and unique across 544,003 rows in the tested January slice.
- Investigated exact duplicates and repeated candidate-key groups; none were found in the tested source slice.
- Validated airport references against the loaded OurAirports snapshot. All observed unmatched codes were PBI; 3,108 origin and 3,109 destination occurrences. Records were retained and flagged, not discarded.
- Wrote six Silver Delta datasets and read them back successfully: 715,229 rows total.
- User confirmed completion of Silver catalog registration and verification.

### Current Fabric artifacts
- Lakehouse: `airline_lakehouse`
- Notebook: `nb_01_bronze_ingestion`
- Notebook: `nb_02_silver_quality`
- Silver catalog table names use the `silver_` prefix.

### Not yet complete
- Gold dimensional model and business metrics.
- dbt adapter/runtime compatibility spike and dbt models.
- Power BI semantic model and report.
- Automated/restartable ingestion, reconciliation and CI/CD for Fabric artifacts.
- CDC-to-Fabric bridge.

### Reproducibility and source-control note
The workspace currently used is `My workspace`, which cannot be connected directly to a Git provider. Notebook source files must therefore be exported/downloaded and committed to the implementation repository under `fabric/notebooks/` for now. A standard Fabric workspace can later be connected to the existing GitHub implementation repository for native Fabric Git integration. Lakehouse table data and raw source CSVs must remain outside Git.


## Resume checkpoint — 2026-12-28

- Implementation repository now contains both Fabric notebook source files under `fabric/notebooks/` (commit `8534b0797503171c9cb0ed8a1f6fb5e59eec2d46`). Their outputs and workspace-specific IDs should be cleaned/parameterized before the polished release; an initial scan found no obvious credentials or local machine paths.
- Gold dimensional model proposal is documented in `fabric/docs/gold-model-design.md` (commit `692ecee20cb32992e6731aba6a600669263f00ee`).
- Proposed fact grain: one BTS-reported flight operation/leg per row. Proposed dimensions: date, carrier and role-playing airport.
- January 2026 candidate business key uniqueness is not yet proven across multiple months.
- Next step: run the dbt/Fabric compatibility spike in the existing workspace, preferring the managed `dbt-fabricspark` Lakehouse adapter if available. Validate read, Delta materialization, tests, authentication and cost before building Gold.
- No F2 capacity, Warehouse or other paid resource has been provisioned or approved. Obtain a task-specific estimate and explicit approval before any spend.
