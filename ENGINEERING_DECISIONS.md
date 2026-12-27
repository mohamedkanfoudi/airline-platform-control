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
