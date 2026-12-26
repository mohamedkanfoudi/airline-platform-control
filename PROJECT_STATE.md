# Project State

**As of:** 2026-12-26  
**Status:** Local foundation and operational schema drafted in GitHub; runtime validation pending  
**Azure budget:** approximately USD 180; no cloud resources provisioned

## Repositories
- Control: https://github.com/mohamedkanfoudi/airline-platform-control
- Implementation: https://github.com/mohamedkanfoudi/airline-operations-data-platform (public)

## Completed in GitHub
- Control roadmap and commit plan expanded for failure-first Senior Data Engineer delivery.
- Implementation repository has state, engineering execution policy, source validation plan and commit conventions.
- Local Docker Compose baseline added: PostgreSQL 16, Redpanda Kafka API and Debezium Connect 2.7.
- Initial synthetic operational SQL schema added: flights, flight_events, outbox_events and flight_status_projection.
- Local development instructions and transactional-outbox failure scenario specification added.

## Not yet verified
- Docker Compose has not been executed; image availability, service health and connectivity are unverified.
- PostgreSQL migration has not been applied or tested.
- Debezium connector has not been registered; CDC has not been tested.
- No external source datasets have been downloaded/profiled.
- No automated tests or GitHub Actions have run.
- No cloud infrastructure or spend.

## Architecture constraints
- Local-first: PostgreSQL + Redpanda Kafka API + Debezium Connect.
- Redpanda is a local development broker, not assumed identical to managed Event Hubs.
- Synthetic PostgreSQL is the controlled source for outbox, CDC, event sourcing and CQRS.
- External sources: BTS historical US domestic performance, OurAirports reference data, NOAA optional METAR/TAF.
- Do not claim global exactly-once; prove idempotency and consistency.
- Use aggregate version/sequence for ordering, not timestamps alone.
- Keep raw datasets, .env files and secrets out of Git.
- Cloud spend requires explicit estimate and approval.

## Next grouped milestone
1. Validate Compose configuration and service startup locally.
2. Inspect PostgreSQL schema, logical WAL settings and replication prerequisites.
3. Add deterministic operational seed generator and transactionally correct outbox write path.
4. Register Debezium PostgreSQL connector and verify insert/update/delete envelopes.
5. Add automated tests for outbox atomicity, connector restart, duplicates and replay.
6. Validate BTS/OurAirports/NOAA source access in parallel and update contracts from observed evidence.

Do not mark runtime capabilities complete without execution evidence.
