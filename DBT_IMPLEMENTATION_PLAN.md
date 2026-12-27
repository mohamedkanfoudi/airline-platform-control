# dbt Implementation Plan — Fabric Analytics

**Status:** Accepted as the planned SQL transformation and analytics-engineering layer; adapter/runtime selection is a mandatory compatibility spike before implementation.
**Primary platform:** Microsoft Fabric.
**Scope:** BTS historical flight performance and OurAirports reference data first; synthetic operational CDC later.

## Why dbt belongs

dbt adds modular SQL models, dependency graphs, source definitions, tests, generated documentation, lineage, environment-aware configuration and CI quality gates. It is not an ingestion engine, a streaming processor or a replacement for Fabric notebooks/pipelines.

## Responsibility boundaries

1. Sources: BTS monthly files, OurAirports snapshots and later synthetic operational CDC.
2. Fabric OneLake/Lakehouse Bronze: immutable raw landing, ingestion metadata, checksums and replayable source snapshots. Fabric ingestion/PySpark owns this boundary.
3. Fabric Silver: typed, normalized and quality-screened canonical data. Use PySpark for source parsing and distributed preparation where appropriate.
4. dbt: SQL-based staging, intermediate, dimensional and fact models, reusable business logic, tests, documentation and lineage.
5. Gold: flight-performance fact, airport dimension, justified carrier/date dimensions and later operational marts.
6. Power BI: semantic model and reports consume approved Gold products.

Do not use dbt to copy raw files into OneLake or replace CDC transport. Do not duplicate the same transformation in PySpark and dbt without a documented reason.

## Adapter and execution-engine decision gate

Do not assume every dbt adapter supports every Fabric item or SQL endpoint. Before selecting the runtime, run a small proof of concept in the active Fabric tenant and verify:

- Adapter maintenance and compatibility with the selected dbt Core version.
- Model creation, incremental materialization and schema operations on the intended Fabric engine.
- Least-privilege authentication suitable for CI.
- Tests, documentation generation and artifact output.
- GitHub Actions execution without embedded secrets.
- Performance and capacity cost within the project budget.

Evaluate a Fabric Warehouse-targeted adapter and a Lakehouse/Spark-compatible route only if each is currently supported for the required operations. Select exactly one primary dbt execution target for the MVP. If the Lakehouse SQL analytics endpoint is read-only or lacks required write capabilities, do not treat it as a writable warehouse. A Fabric Warehouse is an alternative only after tenant availability and cost are checked. Record the evidence in an ADR before full implementation.

## Initial project layout

```text
dbt/
  dbt_project.yml
  packages.yml
  profiles.example.yml
  README.md
  models/
    sources.yml
    staging/
    intermediate/
    marts/
      core/
      reporting/
    schema.yml
  tests/singular/
  macros/
```

Keep this structure proportional: no empty folders or models before their source and business rules are validated. Never commit profiles.yml, tokens or secrets; commit only a sanitized example.

## Modelling and quality standards

- Declare sources and freshness only where a meaningful update cadence exists.
- Define model grain, business keys, owners and descriptions.
- Use generic tests for not-null, unique, accepted values and relationships where valid.
- Add singular tests for cancellation/diversion semantics, airport mapping, delay denominators and duplicate-flight handling.
- Choose incremental strategy only after proving a stable key and late-arriving correction behavior.
- Preserve useful source lineage and ingestion metadata.
- Use explicit casts and timezone/date semantics.
- Fail builds on critical integrity rules; route explainable source defects to quarantine rather than silently dropping them.
- Keep synthetic CDC operational models separate from BTS facts unless a documented conformed key and semantic relationship exist.

## CI/CD and environments

- GitHub Actions installs pinned dependencies, compiles, runs selected tests and publishes manifest/run-results/docs artifacts.
- Pull requests run compile and fast tests; untrusted forks receive no deployment credentials.
- Promote the same reviewed commit Dev → Test → Prod with environment-specific least-privilege credentials and production approval.
- Separate developer schemas from production outputs; developer runs must not overwrite shared production tables.
- Capture run ID, Git SHA, dbt invocation, model status and test failures for observability.

## Cost controls

- First milestone is a compatibility spike, not a second platform deployment.
- Prefer an existing Fabric trial/capacity if active and permitted; do not start/upgrade paid capacity without an estimate and explicit approval.
- Do not add a second warehouse/compute engine unless the spike proves it necessary.
- No Databricks, Airflow or extra orchestrator is required for the MVP.

## Acceptance criteria

1. Adapter/runtime choice has reproducible compatibility evidence and a cost note.
2. dbt compiles in CI from a clean checkout.
3. Source definitions generate useful lineage.
4. Critical models document grain, keys, descriptions and owners.
5. Generic and business-rule tests detect seeded bad records.
6. Incremental models correctly handle updates, duplicates and late corrections, if used.
7. Dev/Test/Prod configuration prevents cross-environment writes.
8. Power BI reads approved Gold products and measures reconcile to independent SQL checks.
9. No secrets, raw bulk data or generated environment-specific profiles are committed.

## Delivery order

1. Complete BTS and OurAirports profiling and contracts.
2. Run adapter/runtime compatibility spike in the active Fabric tenant.
3. Commit dbt project skeleton, pinned dependencies and sanitized configuration.
4. Build staging models and generic tests.
5. Build Gold facts/dimensions and business-rule tests.
6. Add CI compile/test and documentation artifacts.
7. Integrate Fabric orchestration and environment promotion.
8. Extend dbt marts to synthetic CDC only after CDC landing and semantics are validated.