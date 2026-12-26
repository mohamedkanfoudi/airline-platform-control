# Roadmap — Failure-First Airline Data Platform

## Delivery principle
Progress in parallel where safe. Do not make full source profiling a gate for the local foundation or synthetic operational database. Validate each external source before its adapter is finalized. Cloud deployment remains gated by architecture review and a cost estimate.

## Workstreams
1. **Control plane and engineering governance:** two repositories, state, ADRs, commit discipline, evidence and runbooks.
2. **Operational event platform:** PostgreSQL, transactional outbox, Debezium CDC, event sourcing, CQRS and replay.
3. **Streaming correctness:** event time, watermarks, state, ordering, checkpointing, backpressure and recovery.
4. **Historical ingestion:** BTS monthly data, OurAirports dimensions and NOAA weather snapshots; idempotent loads and live-CDC overlap.
5. **Lakehouse/data products:** raw-to-curated layers, contracts, reconciliation, analytical model and semantic layer.
6. **Security and multi-tenancy:** tenant-aware metadata, least privilege, sensitive data controls, audit and retention.
7. **Reliability/performance:** data-product SLOs, observability, Spark/lakehouse tuning, concurrency and cost.
8. **Delivery/recovery:** CI/CD, Terraform, Dev/Test/Prod promotion, rollback, backup and disaster recovery.

## Advanced engineering outcomes
- Prove idempotency under at-least-once delivery; do not claim global exactly-once across independent systems without defining transaction boundaries.
- Prove event ordering using aggregate sequence/version, not wall-clock timestamps alone.
- Demonstrate transactional outbox atomicity and projection rebuild.
- Demonstrate historical snapshot plus CDC boundary reconciliation.
- Demonstrate schema compatibility and controlled breaking-change handling.
- Demonstrate late-data policy, watermark limitations and replay behavior.
- Demonstrate tenant isolation with negative authorization tests.
- Demonstrate SLO breach detection and incident response.
- Measure performance under skew, backpressure, concurrency and small-file pressure.
- Measure recovery time and data loss against declared RTO/RPO.

## Technology selection guardrails
- Local-first: Docker Compose for reproducible development and failure drills.
- PostgreSQL + Debezium for operational CDC and outbox.
- Use a broker compatible with the selected local/cloud path; cloud Event Hubs is optional and cost-gated.
- Select one primary processing/lakehouse execution path after a short technical decision record; avoid running Databricks and Fabric redundantly just to list both.
- Use Python/Pytest for harness and tests; add dbt only where the chosen serving engine supports the intended workflow.
- Terraform only for resources with stable provider support; document unsupported Fabric artifacts rather than pretending they are fully provisioned by IaC.
- Keep Power BI/semantic modeling downstream of validated Gold data.
- Public repo contains code, schemas, synthetic fixtures and evidence summaries, never secrets or bulk licensed/raw data.

## Source strategy
- BTS is historical US domestic reporting-carrier on-time performance, not global flight tracking.
- OurAirports is reference data and must be quality-checked.
- NOAA METAR/TAF is optional enrichment; snapshot responses because API history is limited.
- Synthetic PostgreSQL is the controlled source for CDC, event sourcing, outbox and operational failure scenarios.
- Avoid hard dependency on OpenSky historical data unless access and licensing are independently confirmed.

## Phases
See COMMIT_PLAN.md for commit-level acceptance criteria. The planned sequence is governance, local foundation, operational CDC/events, streaming, backfill, lakehouse, security/multi-tenancy, reliability/performance, CI/CD and disaster recovery.
