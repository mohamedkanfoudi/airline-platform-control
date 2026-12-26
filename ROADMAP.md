# Roadmap

## Phase 0 — Repository and project governance
Create and initialize both repositories, add documentation, branch protection and issue templates.
No application code.

## Phase 1 — Source validation
Validate BTS retrieval, monthly volume and field dictionary; validate OurAirports schemas and keys;
validate NOAA endpoints, schemas, rate limits and retention; record all evidence.

## Phase 2 — Business model and architecture
Confirm business questions, source boundaries, flight grain, natural keys, time semantics, airport
mapping, weather matching limitations and operational event model.

## Phase 3 — Local development foundation
Only after approval: reproducible local services and source database. Define test fixtures and local
cost-free workflow.

## Phase 4 — CDC and event architecture
Debezium, outbox, event sourcing/CQRS, ordering, duplicates, idempotency, schema evolution and replay.

## Phase 5 — Streaming correctness
Event time, watermarks, late events, state, checkpointing, backpressure and recovery.

## Phase 6 — Historical ingestion and backfill
BTS monthly ingestion, deterministic reprocessing, concurrent live CDC, boundary reconciliation and
source-to-target correctness.

## Phase 7 — Lakehouse and analytical data products
Bronze/Silver/Gold or equivalent layers, contracts, data quality, business semantics and analytical model.

## Phase 8 — Security and multi-tenancy
Least privilege, secrets, tenant isolation, sensitive data handling, retention and audit.

## Phase 9 — Reliability and performance
SLOs, alerting, failure drills, Spark tuning, concurrency, workload isolation and cost evidence.

## Phase 10 — CI/CD and environments
GitHub Actions, IaC, Dev/Test/Prod promotion, release artifacts, rollback and deployment validation.

## Phase 11 — Disaster recovery and portfolio evidence
Recovery exercise, final architecture review, benchmark report, runbooks, demo and interview-ready
engineering case studies.
