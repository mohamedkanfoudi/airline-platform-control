# Project State

**As of:** 2026-12-27  
**Status:** Local operational CDC consumer and dead-letter recovery validated; historical ingestion and lakehouse work remain pending  
**Azure budget:** approximately USD 180; no cloud resources provisioned

## Repositories
- Control: https://github.com/mohamedkanfoudi/airline-platform-control
- Implementation: https://github.com/mohamedkanfoudi/airline-operations-data-platform (public)

## Completed in GitHub
- Control roadmap and 56-item commit plan for failure-first Senior Data Engineer delivery.
- Implementation repository state, engineering execution policy, source validation plan and commit conventions.
- Docker Compose baseline: PostgreSQL 16, Redpanda Kafka API and Debezium Connect 2.7.
- Initial operational schema: flights, flight_events, outbox_events and flight_status_projection.
- Local development instructions and transactional-outbox failure scenario.
- Python CDC consumer with Debezium envelope decoding, event application, aggregate-version checks, database-backed idempotency and post-DB-commit crash failpoint.
- Persistent consumer failure tracking and dead-letter storage (migrations 003–005).
- Controlled dead-letter replay, publication metadata, stale-claim recovery and operational runbook.
- Seven consumer unit tests, including five replay utility tests.

## Locally validated with execution evidence
- Docker Compose services started and became healthy; PostgreSQL logical WAL enabled.
- Debezium PostgreSQL connector registered and running; outbox CDC messages reached Redpanda.
- Flight lifecycle events were consumed and applied to the CQRS projection: FlightCreated version 1, FlightStatusChanged versions 2 and 3, and replayed FlightStatusChanged version 4.
- Projection reached DELAYED at aggregate version 4.
- Duplicate delivery of event version 4 returned DUPLICATE and left the projection at DELAYED/version 4.
- Synthetic poison message reached five persisted attempts and was stored in the dead-letter table.
- Valid dead-letter replay was published to the source topic and subsequently applied by the consumer.
- Already-PUBLISHED replay was refused with exit code 2.
- Stale IN_PROGRESS claim was reclaimed under the explicit threshold and moved to FAILED after the synthetic invalid replay.
- Consumer test suite: 7 tests passed; Python modules compiled successfully.
- Operational evidence and procedures are documented in implementation commit f73bb66d6f55f33e93bc2088145a8d1f966529da.

## Not yet verified
- Automated GitHub Actions CI workflow and quality/security gates.
- Full connector outage/restart scenario and source-side insert/update/delete matrix.
- Deterministic projection rebuild from the complete event store.
- Historical BTS loader, OurAirports ingestion and NOAA snapshots.
- Streaming event-time, watermark, late-event and backpressure scenarios.
- Lakehouse layers, analytical products and Power BI semantic model.
- Tenant isolation, authorization-negative tests and sensitive-data policies.
- SLO monitoring, performance benchmarks, backup/restore and measured RPO/RTO.
- Cloud infrastructure; no cloud resources or spend.

## Architecture constraints
- Local-first: PostgreSQL + Redpanda Kafka API + Debezium Connect.
- Redpanda is a local development broker, not assumed identical to managed Event Hubs.
- Synthetic PostgreSQL is the controlled source for outbox, CDC, event sourcing and CQRS.
- External sources: BTS historical US domestic performance, OurAirports reference data, NOAA optional METAR/TAF.
- Do not claim global exactly-once; prove idempotency and consistency within explicit transaction boundaries.
- Use aggregate version/sequence for ordering, not timestamps alone.
- Keep raw datasets, .env files and secrets out of Git.
- Cloud spend requires explicit estimate and approval.

## Next grouped milestone
1. Add a deterministic business command/write path that atomically updates the flight aggregate, appends flight_events and writes outbox_events.
2. Add integration tests for transaction rollback/atomicity and event-store-to-projection rebuild.
3. Exercise Debezium connector restart/outage and validate source metadata, ordering and duplicate behavior.
4. Add structured logs/correlation identifiers and a reproducible local CI workflow.
5. Validate BTS and OurAirports source contracts and implement restartable historical ingestion.
6. Keep cloud deployment gated by architecture review and an explicit cost estimate.

Do not mark runtime capabilities complete without execution evidence.
