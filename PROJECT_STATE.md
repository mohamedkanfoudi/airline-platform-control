# Project State

**As of:** 2026-12-29
**Status:** Local CDC/event consumer foundation implemented and exercised; Fabric Bronze/Silver and dbt Gold models, marts and all six singular tests successfully executed; Power BI semantic model/report intentionally deferred; Fabric batch Gold and dbt tests are complete for January 2026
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
- Latest verified local CDC implementation milestone: f73bb66d6f55f33e93bc2088145a8d1f966529da.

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
- Transformations: Fabric ingestion/PySpark for Bronze and Silver preparation; dbt for modular SQL-based staging, dimensional modelling, facts, reporting marts, tests and documentation.
- Consumption: Power BI semantic model and airline operations dashboard, currently built directly on the flight-level fact and conformed dimensions. Monthly marts remain available in Gold but are excluded from the current semantic model/report scope.
- Batch historical data is the first Fabric vertical slice.
- CDC-to-Fabric integration follows after a compatibility spike; do not assume direct Redpanda/Eventstream compatibility.
- NOAA weather remains optional and deferred until the core analytical product works.

## Not yet implemented or verified
- Deterministic business command path that atomically updates flight, event-store and outbox tables.
- Deterministic projection rebuild from the event store.
- Reproducible connector configuration/registration script.
- Automated PostgreSQL consumer integration tests and GitHub Actions CI.
- Power BI semantic model/report completion is deferred; current semantic model/report work is paused.
- CDC-to-Fabric bridge.
- Streaming event-time/watermark scenarios, multi-tenant security, SLO monitoring, performance benchmarks and DR.
- No F2 capacity or new paid cloud resources have been provisioned or approved.

## Accelerated delivery order
1. Preserve and synchronize the current dbt project source in GitHub.
2. Add and execute dbt tests for model grain, KPI consistency and fact-to-mart reconciliation.
3. Implement the deterministic transactional command path.
4. Implement deterministic projection rebuild and connector setup automation.
5. Resume the Power BI semantic model/report later; when resumed, use `fact_flight_performance` with `dim_date`, `dim_carrier` and `dim_airport` only, excluding monthly marts from the current report.
5. Integrate the synthetic CDC stream into Fabric after selecting a separately validated, secure and cost-aware ingestion path.
6. Return to advanced streaming, schema evolution, multi-tenancy, SLOs, performance, CI/CD and DR as incremental hardening.

## Guardrails
- Do not claim global exactly-once across independent systems.
- Use aggregate version/sequence for ordering, not timestamps alone.
- Keep raw datasets, .env files, PATs and secrets out of Git.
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

### Gold/dbt progress — 2026-12-28
- Fabric-managed dbt job successfully read the Silver Lakehouse sources and materialized dbt models as Lakehouse Delta tables.
- Staging views created: `stg_bts_ontime` and `stg_airports`.
- Dimensions created and row-count validated: `dim_date` (31 rows), `dim_carrier` (14 rows including Unknown), and `dim_airport` (86,603 rows including Unknown).
- Fact created and reconciled: `fact_flight_performance` (544,003 rows and 544,003 distinct flight keys).
- Fact foreign-key validation: zero unresolved date keys and zero invalid carrier/origin/destination dimension keys. Unknown airport members retain unmatched source codes rather than dropping flight records.
- Airline monthly reporting mart validated: 13 carrier-month rows, 544,003 scheduled operations, 517,222 eligible arrivals, 409,747 on-time arrivals and 107,475 delayed arrivals. On-time arrival rate is approximately 79.22%.
- Airport monthly reporting mart validated: 342 destination airport-month groups and 341 origin airport-month groups; each activity type reconciles to 544,003 operations. Origin arrival KPIs are zero by design.
- Both monthly marts now group at calendar year + month + business entity (and activity type for airport mart), not flight date.
- Duplicate-grain checks returned no rows for either monthly mart.
- The five-column flight key has only been validated for January 2026; revalidate before multi-month use.

### dbt test and Git status
- Six singular dbt tests have been designed for monthly grain, KPI consistency and reconciliation, but have not yet been created or executed in the Fabric dbt project.
- The dbt model SQL currently exists in the Fabric-managed dbt job; it has not yet been synchronized into the implementation GitHub repository.
- Keep the dbt project source in Git. Microsoft Fabric's GitHub-connected dbt project mode currently requires `dbt_project.yml` at the repository root and uses a classic GitHub PAT; the job pulls the selected branch on each run. Plan root-level `models/`, `tests/` and `dbt_project.yml` in the existing implementation repository, rather than a nested dbt project folder.
- Current workspace is `My workspace`, which cannot be connected to Fabric workspace Git integration. This does not prevent the separate GitHub source connection supported by a Fabric dbt job.
- Do not commit raw CSVs, OneLake Delta data, credentials, classic PATs or workspace secrets.

### Next checkpoint
1. Connect the Fabric dbt job to the existing implementation GitHub repository, or export the complete dbt project and commit it there.
2. Add and execute the six singular dbt tests.
3. Build the Power BI semantic model and report.
4. Continue CDC-to-Fabric bridge work only after a supported secure path and cost are validated.

## Cost and workspace guardrails
- Existing workspace: `My workspace`; existing Lakehouse: `airline_lakehouse`.
- No F2 capacity, Warehouse or additional paid cloud resource has been provisioned or approved.
- Measure workload cost and obtain explicit approval before starting paid capacity.


## dbt completion checkpoint — 2026-12-29

The implementation repository's root-level dbt project is now connected to the Fabric-managed dbt job through GitHub. The user confirmed that all committed dbt models and all six singular tests passed in Fabric.

### Completed
- Staging views: `stg_bts_ontime`, `stg_airports`.
- Dimensions: `dim_date` (31), `dim_carrier` (14), `dim_airport` (86,603).
- Fact: `fact_flight_performance` (544,003 rows; 544,003 distinct flight keys).
- Reporting marts: `mart_airline_monthly_performance`, `mart_airport_monthly_performance`.
- Six singular tests passed: both mart-grain uniqueness checks, both KPI consistency checks, and both fact reconciliation checks.
- All reported analytical figures remain scoped to BTS January 2026. Revalidate the candidate flight key before multi-month expansion.

### Power BI consumption decision — 2026-12-29
- Current semantic model/report uses the flight-level star schema: `fact_flight_performance`, `dim_date`, `dim_carrier` and `dim_airport`.
- Exclude `mart_airline_monthly_performance` and `mart_airport_monthly_performance` from the current Power BI semantic model. They remain implemented, tested Gold outputs and are not being deleted; they may be evaluated for a later reporting/performance need.
- Build measures from the fact table at flight grain and use dimensions for slicing. Avoid mixing mart-level aggregates with flight-level fact measures in the same current report.
- The current dataset is BTS January 2026 only; do not imply multi-month trends.

### Next milestone — Power BI deferred
Power BI semantic model/report work is intentionally postponed. Keep the existing work intact; do not add more visuals or spend time on report polish now. The next active milestone is the local operational proof: implement the deterministic transactional flight command path, then deterministic projection rebuild, connector setup automation and focused integration tests. Once that proof is complete, reassess the CDC-to-Fabric bridge and resume Power BI later. Rollback/atomicity tests are explicitly deferred; do not treat them as part of the immediate milestone. The dbt model/test implementation milestone is complete for the current January 2026 slice. Keep dbt source in GitHub and use VS Code for authoring; Fabric runs the connected GitHub project.
