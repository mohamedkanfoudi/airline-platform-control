# Engineering Decision Register

Use one ADR per material decision. Suggested format:
- Context and problem
- Constraints
- Options considered
- Decision
- Consequences and trade-offs
- Validation/evidence
- Status and date

## Decisions
- **ADR-003 — Primary analytical platform: Microsoft Fabric.** Accepted 2026-12-27. Fabric OneLake Lakehouse, PySpark/SQL notebooks and Power BI are the primary analytics path. Databricks is not part of this project's MVP to avoid duplicating platforms. The local PostgreSQL/Debezium/Redpanda stack remains the operational CDC engineering environment. CDC-to-Fabric transport remains an implementation spike, not a presumed direct integration. See ARCHITECTURE.md.
- **ADR-011 — dbt for SQL analytics engineering.** Accepted 2026-12-27. dbt is the planned modelling, testing, documentation and lineage layer for curated SQL transformations in Fabric. Fabric ingestion/PySpark retains raw landing and distributed preparation. The exact adapter and writable Fabric execution target are not selected until a tenant-specific compatibility, authentication, incremental-model and cost spike (C038) passes. Do not assume the Lakehouse SQL analytics endpoint is writable. See DBT_IMPLEMENTATION_PLAN.md.
- **ADR-010 — Cost guardrails.** Accepted: no paid Fabric capacity or Azure resource is provisioned without an explicit cost estimate and user approval. Prefer local development and the smallest viable Fabric vertical slice.

## Open decisions
- ADR-001: BTS historical period and volume target beyond the January 2026 validation slice.
- ADR-002: CDC transport/bridge from the operational stream into Fabric.
- ADR-004: Schema registry and data contract tooling.
- ADR-005: CDC event envelope and ordering semantics at the Fabric landing boundary.
- ADR-006: Fabric Lakehouse table/catalog conventions and workspace layout.
- ADR-007: Dev/Test/Prod identity and deployment model.
- ADR-008: Weather-to-flight matching policy if NOAA is added.
- ADR-009: Data retention, privacy and tenant model.

No decision is final merely because a technology appears in a draft diagram. Accepted decisions must have a validation/evidence status; unresolved tenant-specific capabilities remain explicit spikes.


## ADR-012 — Fabric workspace source control and artifact boundaries (2026-12-27)

**Decision**
- Keep the two-repository model. The control repository stores plans, architecture, decisions and status. The implementation repository stores executable source, including Fabric notebook exports.
- Store Fabric notebook definitions and supporting code in the implementation repository under `fabric/`.
- Do not commit OneLake Delta table contents, raw source CSVs, secrets, tokens or workspace-specific credentials.
- Use native Fabric Git integration when the project is moved from `My workspace` to a standard Fabric workspace. Until then, export/download notebook definitions and commit them manually.

**Rationale**
- Fabric Git integration supports Lakehouse and Notebook item definitions, but `My workspace` cannot connect to a Git provider.
- Lakehouse Git integration versions metadata, not the data stored in Lakehouse tables or Files.
- Avoid creating a third repository or duplicating the actual data lake in Git.

**Consequences**
- The notebook source in Git is the reviewable source of truth for transformations; OneLake remains the data plane.
- A standard workspace and Git connection are a later ALM step, not a prerequisite for current notebook development.
- Notebook exports must be checked for output leakage, credentials and environment-specific values before commit.


## ADR-013 — Separate historical analytics from real-time operational analytics (2026-12-28)

**Decision**
- Keep the Fabric Lakehouse as the analytical system of record for historical BTS/OurAirports Bronze, Silver and dbt Gold products.
- Retain PostgreSQL → Debezium → Redpanda → Python as the project's operational CDC/event-processing foundation.
- Plan a bounded Fabric Real-Time Intelligence extension after the Gold batch product is working: validate a supported event ingestion bridge, route operational CDC events through Eventstream to an Eventhouse/KQL database, and use KQL for event-time, status-transition, freshness and operational time-series analysis.
- Do not duplicate the historical BTS fact model in Eventhouse. Do not use Eventhouse as a replacement for the Lakehouse or dbt Gold.
- Keep the third-party 14-day trial API out of the Bronze dependency chain. The likely OAG Flight Info API evaluation trial has a 14-day/100-hit limit and restrictive evaluation licence terms; only reconsider a public API after confirming its identity, permitted storage/derivative-use rights, quotas and streaming delivery model.

**Rationale**
- Lakehouse/Delta is the appropriate home for governed historical analytical data and dimensional Gold models.
- Eventhouse/KQL is purpose-built for time-oriented, high-volume event and telemetry analysis; it demonstrates a distinct real-time workload rather than another copy of the same warehouse.
- The project already has a realistic CDC source. A separate commercial API is not necessary to demonstrate streaming engineering.

**Implementation gates**
1. Finish and reconcile dbt Gold for the BTS historical product.
2. Prove a supported and secure CDC-to-Fabric Eventstream bridge; do not assume the local Redpanda broker is directly reachable from Fabric.
3. Validate event schema, ordering/version, event-time vs ingestion-time, checkpoint/replay, duplicate handling, retention and capacity consumption.
4. Create Eventhouse/KQL assets only when the bridge proof is feasible and cost is understood. Keep F2 paused when not actively testing.

**Status:** Architecture decision accepted; Eventstream/Eventhouse implementation deferred until after Gold and bridge validation.
