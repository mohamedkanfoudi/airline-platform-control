# Session Log

## 2026-12-27 — CDC consumer, idempotency and dead-letter recovery
- Verified the local PostgreSQL/Redpanda/Debezium stack and registered the PostgreSQL outbox connector.
- Implemented the Python consumer with Debezium envelope decoding, event application, aggregate-version validation, a PostgreSQL idempotency ledger and offset commit after database transaction.
- Exercised the flight event lifecycle through versions 1–3 and the post-DB-commit crash/re-delivery scenario.
- Added persistent failure tracking and dead-letter storage in migrations 003–005.
- Added bounded retry with exponential backoff, poison-message dead-lettering and a replay utility that preserves the original topic/key and records publication metadata.
- Added stale replay-claim recovery with an explicit minimum 900-second threshold.
- Validated a successful dead-letter replay: event version 4 was published and applied; projection reached DELAYED/version 4.
- Validated duplicate delivery: the same event returned DUPLICATE and projection remained DELAYED/version 4.
- Validated the normal replay command refuses an already-PUBLISHED record with exit code 2.
- Validated persistent failure attempts, dead-letter state transitions and stale-claim recovery using synthetic test records.
- Added five replay utility unit tests; complete consumer test suite reported 7 tests passing. Python compilation succeeded.
- Added implementation runbook at docs/operations/DEAD_LETTER_RECOVERY.md.
- Implementation milestone commit: f73bb66d6f55f33e93bc2088145a8d1f966529da (feat(consumer): add resilient dead-letter recovery).
- These are local runtime and automated test validations. No GitHub Actions CI, external historical source ingestion, lakehouse deployment or cloud infrastructure has been validated/provisioned.

## 2026-12-26 — Accelerated execution and local foundation
- User requested faster progression, multiple advanced tasks per response, and synchronized GitHub updates; avoid pausing after each individual source-schema test.
- Expanded control roadmap and commit plan for local foundation, CDC/outbox, streaming, backfill, security, reliability, CI/CD and disaster recovery.
- Added implementation repository state, engineering execution policy, source validation plan and commit conventions.
- Added local Docker Compose baseline: PostgreSQL 16, Redpanda Kafka API and Debezium Connect 2.7.
- Added .env.example and local development instructions.
- Added initial PostgreSQL operational schema for flights, flight_events, outbox_events and flight_status_projection.
- Added transactional-outbox atomicity failure scenario specification.
- These are GitHub configuration/schema/documentation commits only. No local Docker execution, database migration, connector registration, automated test, external data download or cloud deployment has been performed.
- .gitignore already existed; no overwrite attempted.



## 2026-12-27 — Repository review and accelerated Fabric direction
- Reviewed both GitHub repositories against the latest implementation commit and actual tracked documentation/code.
- Corrected both READMEs and both PROJECT_STATE files so they no longer claim that implementation has not started.
- Updated the control roadmap and commit plan to prioritize a thin Fabric batch MVP after minimum local operational proof, rather than waiting for all advanced streaming/failure scenarios.
- Selected Microsoft Fabric as the primary analytical platform; kept PostgreSQL/Debezium/Redpanda as the local operational CDC engineering path.
- Explicitly left the CDC-to-Fabric bridge as a compatibility/cost spike; no direct Redpanda/Eventstream integration is assumed.
- Recorded the local BTS January 2026 and OurAirports files as staged inputs, not as fully profiled or accepted sources.
- No code, local files, cloud resources or capacity were changed/provisioned in this documentation update.
- Next: finish the minimum atomic command/projection-rebuild proof, then implement the first Fabric batch vertical slice: OneLake Bronze → Fabric Silver → Gold → Power BI.


## 2026-12-27 — dbt added to the Fabric enterprise architecture
- User requested dbt be included to strengthen the project as an enterprise-grade analytics engineering portfolio.
- Accepted dbt as the SQL modelling, testing, documentation and lineage layer; Fabric ingestion/PySpark remains responsible for raw landing and distributed preparation.
- Added a mandatory adapter/runtime/authentication/incremental-model/cost compatibility spike before implementation.
- Added C038 and C057–C060 delivery milestones for compatibility, models, tests, Gold marts and CI/CD.
- No adapter, Fabric Warehouse, extra capacity or cloud resource has been provisioned or selected by this documentation change.


## 2026-12-27 — Fabric Bronze and Silver batch MVP
- Created the `airline_lakehouse` Lakehouse in the existing 60-day Fabric trial workspace; no additional capacity was created.
- Loaded six source datasets into Bronze: BTS January 2026 and five OurAirports datasets.
- Bronze row counts: 544,003 BTS; 86,602 airports; 30,427 airport frequencies; 249 countries; 3,989 regions; 49,959 runways.
- Built the Silver PySpark quality notebook and corrected BTS flight-date parsing for the actual source timestamp format.
- Evaluated candidate keys; the five-column date/carrier/flight-number/origin/destination key was complete and unique for all 544,003 tested records.
- No exact source-row duplicates or repeated selected-key groups were found.
- Reference validation identified only PBI as unmatched in the loaded OurAirports snapshot (3,108 origin and 3,109 destination occurrences); records were retained and flagged.
- Persisted and read back all six Silver Delta datasets successfully: 715,229 rows.
- User confirmed completion of Silver catalog registration.
- Remaining: export Fabric notebook sources to the implementation repository, then design Gold, validate dbt compatibility, build Power BI and implement CI/CD.
- Source-control limitation: My workspace cannot connect directly to Git. Keep notebook source in the implementation repository until the project moves to a standard Fabric workspace.
- No raw CSVs, Delta data or credentials are to be committed.


## 2026-12-28 — dbt Gold marts and GitHub checkpoint
- Proved Fabric-managed dbt execution against the existing Lakehouse: staging views, dimensions, flight fact and reporting marts materialized successfully.
- Validated dimensions: dim_date 31 rows; dim_carrier 14 rows including Unknown; dim_airport 86,603 rows including Unknown.
- Validated fact_flight_performance: 544,003 rows, 544,003 distinct flight keys, zero unresolved date keys and zero invalid carrier/origin/destination dimension keys.
- Corrected both reporting marts to true monthly grain (calendar year + month + carrier, and calendar year + month + airport + activity type); date_key is no longer part of the reporting grain.
- Airline monthly mart: 13 carrier-month rows, 544,003 operations, 517,222 eligible arrivals, 409,747 on-time arrivals and 107,475 delayed arrivals (79.22% overall on-time arrival rate).
- Airport monthly mart: destination 342 airport-month groups / 544,003 operations; origin 341 airport-month groups / 544,003 operations. Origin arrival KPIs are zero by design.
- Both monthly mart duplicate-grain validation queries returned no rows.
- Six singular dbt tests were proposed (two grain, two KPI consistency, two fact-to-mart reconciliation) but have not yet been created or run.
- GitHub checkpoint updated to distinguish implemented Fabric/dbt results from uncommitted dbt SQL source and pending dbt tests.
- Microsoft documentation confirms Fabric dbt jobs can run a GitHub-hosted dbt project, pulling the selected branch at each run. GitHub mode currently requires dbt_project.yml at repository root and a classic PAT; no subdirectory project path is supported.
- Existing implementation repository will remain the single code repository. Planned layout is root-level dbt_project.yml plus models/ and tests/ alongside existing consumer/, fabric/, source-database/ and docs/.
- My workspace still cannot use Fabric workspace Git integration; this is separate from the dbt job's GitHub project source connection.
- No paid capacity or new cloud resource was started.


## 2026-12-29 — CDC-to-Fabric priority and repository reconciliation
- User changed the immediate delivery order: start CDC-to-Fabric integration first; expand BTS history with additional monthly inserts after the CDC path is flowing; analyse the combined dataset later.
- Power BI remains postponed. Rollback/atomicity failure-injection tests and broad hardening remain postponed; essential event-contract, idempotency and reconciliation checks are still required.
- Reviewed both repositories and found stale/conflicting statements: implementation PROJECT_STATE said dbt tests had not run even though the user-confirmed Fabric run passed all six; both READMEs and Fabric checkpoint still named Power BI/local command-path completion as the next milestone.
- Reconciled current state and priorities across both repositories. Existing C001–C060 IDs retained; added C061–C066 for CDC bridge selection, bridge implementation, raw landing, canonical processing, reconciliation and operational analytics.
- No application code, Fabric workspace artifacts, cloud resources or paid capacity were changed by this documentation update.
- Next: C061 compatibility spike. Inspect actual tenant-supported ingress options and prove connectivity/authentication/schema/ordering/checkpoint-replay/cost before choosing the bridge. Then implement a thin raw CDC landing in OneLake.
- After CDC is flowing: C026–C027 monthly BTS manifest and restartable loader; revalidate the five-column flight key across months before changing dbt incremental models.
- Resume Power BI only after CDC and historical expansion are stable.
