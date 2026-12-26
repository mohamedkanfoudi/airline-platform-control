# Project State

**As of:** 2026-12-26  
**Status:** Documentation established; ready for accelerated local foundation and operational-source work  
**Implementation status:** No application implementation or cloud infrastructure has been deployed  
**Azure budget:** approximately USD 180; reconfirm before any spend

## Repositories
- Control: https://github.com/mohamedkanfoudi/airline-platform-control
- Implementation: https://github.com/mohamedkanfoudi/airline-operations-data-platform (public)

## Agreed direction
Build one coherent airline operations data platform. The project must demonstrate Senior Data Engineer behavior through design, deliberate failure injection, diagnosis, recovery, automated regression tests and evidence.

Do not block all progress on exhaustive profiling of every external source. Build the local engineering foundation and synthetic PostgreSQL operational model while validating BTS, OurAirports and NOAA just before their adapters are finalized.

## Data sources
- BTS Reporting Carrier On-Time Performance: historical US domestic flight performance.
- OurAirports: airport/runway/country/region reference data; public domain, quality not guaranteed.
- NOAA Aviation Weather Center: optional METAR/TAF enrichment; persist snapshots because API history is limited.
- Synthetic PostgreSQL: mandatory controlled operational source for CDC, transactional outbox, event sourcing and CQRS.
- OpenSky historical data is not a core dependency due access/licensing uncertainty.

## Mandatory senior-level challenges
1. Event sourcing and CQRS.
2. Stateful streaming, event time, watermarks and late data.
3. Historical backfill while live CDC continues.
4. Security, privacy and tenant isolation.
5. Transactional outbox and distributed consistency.
6. At-least-once delivery, idempotency, deduplication and replay.
7. Schema evolution and compatibility.
8. Metadata-driven multi-tenant ingestion.
9. Data-product SLOs, observability and incident response.
10. Performance: skew, shuffle/spill, small files and concurrent workloads.
11. CI/CD, IaC, release promotion and rollback.
12. Backup, disaster recovery and measured RPO/RTO.

## Execution constraints
- Local-first, reproducible Docker environment.
- No bulk datasets or secrets in Git.
- No cloud resource creation until cost estimate and explicit approval.
- Avoid unsupported claims of global exactly-once semantics.
- Every failure scenario has a reproducible injection and correctness proof.
- Commit IDs in COMMIT_PLAN.md are planning IDs; split commits as needed.

## Current verified position
- Both repository URLs supplied by the user.
- Control repository documentation and project README are present.
- Project repository README is present; control-only state files remain in control repository.
- No code, data download, schema profiling, tests, Azure deployment or GitHub Actions execution has been performed in this session.

## Next work
Begin with local foundation and operational data model. In parallel, validate one BTS monthly archive, OurAirports files and NOAA sample responses. Update state only when actual evidence is available.
