# Test Strategy

## Test layers
- Static checks: formatting, linting, type checks, secret scanning and contract linting.
- Unit tests: parsing, keys, normalization, ordering, deduplication and business rules.
- Contract tests: producer payloads against versioned contracts.
- Integration tests: PostgreSQL, Debezium and broker interactions.
- End-to-end tests: source to curated target and reconciliation.
- Failure tests: controlled outage, restart, duplicate, delay, schema change and partial completion.
- Performance tests: throughput, latency, skew, shuffle, file counts, cost and concurrency.
- Security tests: least privilege, tenant boundary, secrets and audit behavior.

## Non-negotiable assertions
- No silent data loss.
- Replays are safe and deterministic within documented semantics.
- Business keys and event ordering rules are explicit.
- A green job status is not sufficient evidence of data correctness.
- Source/target counts and aggregate checks are used where meaningful.
- Failure tests are repeatable and clean up after themselves.

## Evidence
Store small test reports, sanitized logs, metrics snapshots and benchmark summaries. Never store
secrets, access tokens or large source data.
