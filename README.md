# Airline Platform Control

Private project-control repository for the Airline Operations Data Platform.

This repository is the durable project memory: architecture, decisions, source validation, roadmap, commit plan, failure catalogue, current state and session notes.

The executable implementation lives in [airline-operations-data-platform](https://github.com/mohamedkanfoudi/airline-operations-data-platform).

## Current project status — 29 December 2026

The local operational CDC foundation is running and has been exercised:

- PostgreSQL 16 with logical replication enabled.
- Debezium PostgreSQL outbox connector.
- Redpanda Kafka-compatible broker for local development.
- Python consumer with idempotency, aggregate-version validation and CQRS projection.
- Persistent retry tracking, dead-letter storage, replay and stale-claim recovery.
- Seven automated consumer unit tests; local replay and duplicate-delivery scenarios manually validated.

The Fabric batch MVP has progressed through Bronze, Silver and dbt Gold. The GitHub-connected Fabric dbt job has successfully run all committed models and all six singular tests. The next analytical milestone is the Power BI semantic model and dashboard; local operational hardening continues in parallel.

## Target outcome

A reproducible airline operations data platform with:

1. Synthetic operational PostgreSQL source and CDC/event pipeline.
2. Historical BTS US domestic on-time data and OurAirports reference data.
3. Microsoft Fabric Lakehouse on OneLake with Bronze, Silver and Gold layers.
4. Fabric PySpark ingestion/preparation plus dbt SQL models, tests, documentation and lineage.
5. Power BI semantic model and an airline operations dashboard (next milestone).
6. CI/CD, security, observability, performance and recovery evidence.

Fabric is the selected analytical target. Local PostgreSQL, Debezium and Redpanda remain the inexpensive engineering/test environment. The exact supported ingestion bridge into Fabric will be validated before it is committed as an architecture dependency.

See [DBT_IMPLEMENTATION_PLAN.md](DBT_IMPLEMENTATION_PLAN.md) for the dbt architecture, adapter decision gate and delivery criteria.

## Operating rules

- Treat PROJECT_STATE.md as the authoritative current status.
- Before resuming, read PROJECT_STATE.md, ROADMAP.md, COMMIT_PLAN.md and relevant architecture decisions.
- Distinguish implemented, locally tested, automated-tested and cloud-deployed capabilities.
- Do not claim source validation, tests or deployments without evidence.
- Do not commit secrets, bulk raw data or private operational information.
- Cloud resources and paid capacity require a cost estimate and explicit approval.
- Keep implementation details and executable code in the implementation repository.

## Repositories

- Control: https://github.com/mohamedkanfoudi/airline-platform-control
- Implementation: https://github.com/mohamedkanfoudi/airline-operations-data-platform
