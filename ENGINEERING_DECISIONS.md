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
