# Project Charter

## Mission
Build a coherent airline operations data platform that demonstrates senior data engineering
capabilities through design, implementation, deliberate failure injection, diagnosis, recovery,
and evidence-based validation.

## Learning outcomes
1. Event sourcing and CQRS.
2. Stateful stream processing and event-time correctness.
3. Historical backfill while live CDC continues.
4. Security, privacy and tenant isolation.
5. Distributed consistency, idempotency and duplicate handling.
6. Schema evolution and compatibility.
7. Metadata-driven multi-tenant ingestion.
8. Data-product reliability, observability and SLOs.
9. Performance, workload isolation and disaster recovery.
10. CI/CD, infrastructure as code and controlled Dev/Test/Prod promotion.

## Engineering standard
A feature is not complete because the happy path works. Each major capability must have:
- design and explicit assumptions;
- normal-path implementation;
- at least one realistic failure scenario;
- detection and diagnosis;
- recovery procedure;
- automated regression test;
- evidence of correctness;
- documented trade-offs and limitations.

## Scope boundaries
- Airline operations is the business domain.
- BTS historical US domestic flight performance is the historical analytical backbone.
- OurAirports is the open airport reference source.
- NOAA Aviation Weather Center is an optional live weather enrichment source with short historical retention.
- A synthetic PostgreSQL operational application is the controlled source for CDC, event sourcing, outbox and failure simulation.
- Public datasets are not treated as a production airline's private operational system.
- No paid data source is a core dependency.

## Constraints
- Azure budget available at planning time: approximately USD 180. Reconfirm before provisioning.
- Prefer local reproducible development first; cloud resources must be explicitly budgeted and stoppable.
- Target data scale: 10–50 million historical records where practical and affordable.
- No bulk data files or secrets committed to Git.
- No implementation until source validation and architecture baseline are approved.
