# Commit Plan — Incremental Delivery and Failure Engineering

**Execution mode:** move quickly; do not block all progress on exhaustive source profiling. Validate source details just before each source adapter is finalized. Architecture, local foundation, synthetic operational source and failure harness can progress immediately.

**Commit rule:** each commit is small, reviewable and has an acceptance test or documented reason why a test is not applicable. Failure scenarios are first-class deliverables, not optional polish. Status is tracked in PROJECT_STATE.md.

## Phase 0 — Repository governance
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C001 | DOCS | Initialize both repositories | Purpose, links, rules and state are present |
| C002 | DOCS | Record source strategy and architecture assumptions | Assumptions, constraints and open decisions documented |
| C003 | DOCS | Define failure-test lifecycle and evidence format | Every scenario has injection, detection, recovery and proof fields |

## Phase 1 — Local engineering foundation
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C004 | INFRA | Define reproducible local Docker environment | Services and versions are pinned; clean start/stop documented |
| C005 | FEAT | Add configuration and environment settings | No secrets in source; validation rejects invalid config |
| C006 | TEST | Add CI baseline: lint, unit tests, dependency/security checks | Pull request workflow runs reproducibly |
| C007 | FEAT | Add structured logging, correlation IDs and health checks | Logs correlate a source event through processing |
| C008 | DOCS/TEST | Add runbook and local failure-injection harness | Failure can be triggered and evidence captured repeatably |

## Phase 2 — Airline operational source, events and CDC
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C009 | FEAT | Model PostgreSQL operational aggregates and migrations | Constraints, indexes and version fields tested |
| C010 | FEAT | Implement transactional business update + outbox write | Both commit or neither commits |
| C011 | TEST | Inject application crash around transaction boundaries | No committed business change without corresponding outbox event |
| C012 | FEAT | Add Debezium connector configuration and CDC envelope handling | Insert/update/delete captured with source metadata |
| C013 | TEST | Simulate connector outage, restart and replay | No silent loss; duplicate delivery tolerated |
| C014 | TEST | Inject duplicate and out-of-order events | State never regresses; deterministic result |
| C015 | FEAT | Implement idempotency and aggregate-version guards | Replays converge to same target state |
| C016 | TEST | Exercise delete/tombstone and primary-key edge cases | Delete semantics explicit and verified |
| C017 | FEAT | Add event store and CQRS projection | Projection rebuilds deterministically from event history |
| C018 | TEST | Corrupt or lag projection; rebuild from event log | Rebuild matches expected projection |
| C019 | TEST | Evolve source schema additively and breaking | Compatibility policy detects/handles each case |

## Phase 3 — Streaming correctness
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C020 | FEAT | Add streaming consumer and durable checkpoints | Restart resumes from committed progress |
| C021 | FEAT | Implement event-time processing and watermark policy | Event-time behavior is explicit and tested |
| C022 | TEST | Inject late, very-late and out-of-order events | Late-data routing/updates follow policy |
| C023 | TEST | Kill worker during processing and restart | State/output converge without loss or double-counting |
| C024 | TEST | Generate skew and backpressure | Lag, throughput and resource saturation observable |
| C025 | PERF | Tune partitioning, parallelism and state size | Before/after benchmark with correctness unchanged |

## Phase 4 — Historical data and live CDC coexistence
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C026 | FEAT | Add BTS monthly download manifest and immutable landing | Source month, URL, checksum and ingestion run recorded |
| C027 | FEAT | Add restartable, idempotent historical loader | Re-running a month produces same logical result |
| C028 | TEST | Interrupt backfill at multiple checkpoints | Resume has no gaps or duplicates |
| C029 | FEAT | Define snapshot/CDC high-watermark boundary | Boundary algorithm documented and deterministic |
| C030 | TEST | Run historical backfill while CDC is active | Reconciliation proves final state correct |
| C031 | FEAT | Add airport reference ingestion and unknown-member handling | Unmatched codes quarantined/observable |
| C032 | FEAT | Add NOAA snapshot ingestion and retention | API response persisted with retrieval metadata |
| C033 | TEST | Simulate API outage, rate limit, stale and late weather | Retry/backoff and stale-data policy verified |

## Phase 5 — Lakehouse and analytical products
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C034 | FEAT | Implement raw/bronze immutable landing | Replayable source data and metadata retained |
| C035 | FEAT | Implement silver canonical models and contracts | Schema and quality checks gate promotion |
| C036 | TEST | Inject malformed, missing and duplicate source batches | Quarantine and completeness controls work |
| C037 | FEAT | Build flight operations and event-history marts | Grain, keys and metric definitions documented |
| C038 | SPIKE | Validate dbt adapter/runtime against the selected Fabric engine | Reproducible compile/model/test/authentication proof and cost note; ADR records the chosen target |
| C039 | TEST | Change upstream schema/meaning and test consumers | Breaking changes detected before publication |

## Phase 6 — Security, privacy and multi-tenancy
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C040 | FEAT | Add tenant-aware metadata and source registry | New tenant onboarded by config, not code fork |
| C041 | TEST | Attempt cross-tenant reads/writes | Isolation tests deny access |
| C042 | FEAT | Add least-privilege roles and secret management | No credentials in Git, images or logs |
| C043 | TEST | Inject secret leak and privilege escalation attempts | Detection, rotation and audit runbook exercised |
| C044 | FEAT | Add retention/deletion and sensitive-field policies | Deletion/retention behavior auditable |

## Phase 7 — Reliability, observability and performance
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C045 | FEAT | Define data-product SLOs and service indicators | Freshness, completeness and correctness measurable |
| C046 | TEST | Cause SLO breaches and alerting failure | Alerts contain actionable context; monitoring gap detected |
| C047 | FEAT | Add source-to-target reconciliation and data-quality scorecards | Reconciliation runs automatically |
| C048 | TEST | Inject skew, small files, shuffle/spill and slow queries | Baselines and diagnosis evidence captured |
| C049 | PERF | Optimize workload and storage layout | Measured improvement with no correctness regression |
| C050 | TEST | Run concurrent ingestion, backfill and analytics | Conflicts and workload interference controlled |

## Phase 8 — CI/CD, environments and recovery
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C051 | INFRA | Terraform modules and environment configuration | Plan is reviewable; no secrets/state committed |
| C052 | FEAT | Dev/Test/Prod promotion workflow | Same tested artifact promoted between environments |
| C053 | TEST | Break deployment and exercise rollback | Previous version restored and verified |
| C054 | FEAT | Backup, restore and replay procedures | Recovery runbook is executable |
| C055 | TEST | Simulate critical service/region loss | Measured RPO/RTO meet declared objectives |
| C056 | DOCS | Final architecture, benchmark and incident case studies | Portfolio evidence is reproducible and interview-ready |

## Phase 9 — dbt analytics engineering
| Commit | Type | Objective | Acceptance |
|---|---|---|---|
| C057 | FEAT | Add dbt project, source declarations and staging models | Clean compile; source lineage and documented model contracts |
| C058 | TEST | Add dbt generic and business-rule tests | Seeded duplicate, null, invalid-code and metric-rule defects fail expected tests |
| C059 | FEAT | Build dbt Gold facts/dimensions and reporting marts | Grain, keys, incremental strategy and metric definitions documented; Power BI reconciles |
| C060 | INFRA | Add dbt CI and environment-aware deployment | PR compile/tests and Dev→Test→Prod promotion use protected credentials and produce artifacts |

**Important:** IDs are planning identifiers, not a promise that every task will be exactly one Git commit. Split work where reviewability requires it. Never mark a scenario VERIFIED without stored test output or reproducible evidence.

## Verified execution evidence — 2026-12-27

- **C008 (partial):** local failure-handling and dead-letter recovery runbook plus replay/failure procedures committed. Full repeatable failure-injection harness and repository CI remain separate work.
- **C013 (partial):** consumer crash/redelivery and dead-letter replay paths were exercised locally. A dedicated Debezium connector outage/restart test remains outstanding.
- **C015 (verified for current consumer scope):** database-backed event idempotency and aggregate-version guard implemented; duplicate version-4 delivery returned DUPLICATE and left the projection unchanged at DELAYED/version 4.
- **C017 (partial):** event store and CQRS projection are implemented and lifecycle events applied; deterministic full projection rebuild is not yet implemented/verified.
- Implementation evidence: commit f73bb66d6f55f33e93bc2088145a8d1f966529da in airline-operations-data-platform; seven unit tests passed, Python compilation succeeded, and manual local replay/duplicate checks passed.
- Do not treat these partial items as fully complete until their remaining acceptance criteria are exercised.

## CDC-to-Fabric integration work — added 2026-12-29

The existing C001–C060 identifiers remain unchanged. The following work extends the plan; these items are not complete.

| ID | Type | Task | Acceptance |
|---|---|---|---|
| C061 | SPIKE | Select and prove a supported CDC transport into Fabric | A tenant-supported route is demonstrated with secure authentication, documented topology, event schema, ordering behavior, checkpoint/replay behavior and a cost estimate. No paid resource is started without approval. |
| C062 | FEAT | Implement the selected CDC bridge and source configuration | Reproducible configuration is version-controlled; credentials are externalized; source events reach the approved Fabric ingress. |
| C063 | FEAT | Land raw operational CDC events in OneLake | Preserve original event envelope plus event ID, aggregate ID/type/version, source topic/partition/offset where available, source/commit timestamp, ingestion timestamp and ingestion run metadata. |
| C064 | FEAT | Build canonical CDC Bronze/Silver processing | Parse supported event types, retain unknown types safely, distinguish event time from ingestion time, and make processing restartable/idempotent. |
| C065 | TEST | Reconcile CDC ingestion and replay with PostgreSQL | Demonstrate duplicate handling, replay/restart behavior, aggregate-version ordering and source-to-Fabric count/state reconciliation. This is focused integration validation, not the deferred rollback/failure-injection suite. |
| C066 | FEAT | Publish an operational event-history/current-state analytical model | Define event-history and current-state grains; keep synthetic operational data clearly separate from BTS historical facts. |

## Accelerated execution order — supersedes strict phase order

The phase IDs remain stable. The user's current priority is Fabric CDC integration first, followed by expansion of historical BTS months. Power BI and non-essential hardening remain paused.

1. **CDC-to-Fabric first:** C061 compatibility spike; then C062–C065 for a thin, reliable CDC landing and reconciliation path; C066 for the first operational analytical model.
2. **Complete only prerequisites that directly block the bridge:** inspect the existing outbox event contract, connector configuration and local Redpanda exposure. Do not make the unfinished command API, projection rebuild or rollback suite a gate unless the selected bridge requires them.
3. **Historical expansion after CDC is flowing:** implement C026–C027 for monthly BTS manifest/immutable landing and restartable loading; revalidate the five-column flight key across months; then update Silver/dbt incrementally and reconcile multi-month totals.
4. **Power BI:** explicitly deferred until CDC integration and the next historical-data expansion are stable.
5. **Later hardening:** C011, C028, C036, C039, C060, advanced streaming, security, CI/CD, performance and DR remain deferred unless a concrete integration blocker makes a focused check necessary.

C034/C035 are partially complete for the initial January/OurAirports slice; C038/C057/C058 are verified for the current Fabric environment; C059 is verified for January 2026 only. Do not repeat completed adapter/dbt setup without a specific reason.

## Fabric MVP acceptance

- BTS January 2026 and OurAirports source contracts recorded; keys, date fields, nulls, duplicates and airport-code coverage profiled.
- Raw inputs landed immutably in OneLake Bronze with source path, ingestion timestamp, file checksum and run identifier.
- Silver tables have explicit schemas, normalization, deduplication and quarantine outputs.
- Gold flight-performance fact and airport dimension have documented grain, relationships and metric definitions.
- Re-running an ingestion is idempotent and reconciliation reports row counts and key metrics.
- Power BI semantic model exposes a concise set of punctuality, cancellation, diversion and delay measures.
- No paid capacity/resource is created without a cost estimate and explicit approval.


## Fabric MVP execution update — 2026-12-27

The initial batch slice for Phase 5 has progressed beyond planning:

- **C034 — PARTIAL / initial slice delivered:** six source datasets landed to OneLake Bronze (BTS January 2026 plus five OurAirports datasets), 715,229 rows total. Immutable versioning/checksum-based rerun controls remain open.
- **C035 — PARTIAL / initial slice delivered:** six Silver Delta datasets created and read back successfully, 715,229 rows total. BTS date parsing, candidate-key validation and airport-reference flags are implemented. Full quarantine and automated contract gates remain open.
- **C036 — NOT COMPLETE:** malformed/missing/duplicate batch failure injection and automated quarantine acceptance tests remain.
- **C037 — NOT STARTED:** Gold facts/dimensions and analytical marts remain.
- **C038 — NOT STARTED:** dbt adapter/runtime compatibility spike remains mandatory before selecting the writable target.
- **C039 — NOT STARTED:** downstream schema compatibility tests remain.

Do not mark C034/C035 fully complete until ingestion is restartable/reconcilable and Silver contracts/quarantine gates are reproducible from a clean checkout. The user confirmed Silver catalog registration after the path-based Delta read-back passed.


## Resume checkpoint update — 2026-12-28

- **Fabric notebook source:** committed in the implementation repository under `fabric/notebooks/` (commit `8534b0797503171c9cb0ed8a1f6fb5e59eec2d46`). Source cleanup remains a follow-up because the exports include execution outputs and workspace-specific identifiers.
- **C034 — PARTIAL:** initial Bronze batch slice delivered; immutable source versioning, checksum and restartable/idempotent ingestion remain open.
- **C035 — PARTIAL:** initial Silver batch slice delivered and catalog registration confirmed; automated contracts, quarantine and promotion gates remain open.
- **C037 — DESIGN DOCUMENTED / IMPLEMENTATION NOT STARTED:** Gold fact grain, dimensions, KPI definitions and quality gates documented in `fabric/docs/gold-model-design.md` (implementation commit `692ecee20cb32992e6731aba6a600669263f00ee`). Historical flight-performance Gold is the first deliverable; event-history marts remain dependent on the synthetic CDC feed.
- **C038 — NEXT:** run a compatibility spike for the Fabric-managed dbt Lakehouse adapter (`dbt-fabricspark`) against the existing Lakehouse. Prove source read, Delta model materialization, source/model tests, authentication and cost. Evaluate `dbt-fabric` + Warehouse only if the Lakehouse path fails or requirements justify it.
- **C057–C059 — BLOCKED BY C038:** do not create the dbt project/models until the selected adapter and writable target are proven.
- **Cost guardrail:** do not create a Warehouse or start F2 capacity until the required operation and estimated spend are presented and explicitly approved.


## dbt completion update — 2026-12-29

The user confirmed that the GitHub-connected Fabric dbt job successfully executed all committed models and all six singular tests.

- **C038 — VERIFIED for current Lakehouse path:** Fabric-managed dbt job successfully reads the Silver Lakehouse sources and materializes the dbt models. Adapter/runtime compatibility was proven by successful execution in the user's Fabric environment.
- **C057 — VERIFIED for current project scope:** root-level dbt project, source declarations and staging models are committed and execute successfully.
- **C058 — VERIFIED for current project scope:** all six singular tests passed (airline/airport monthly grain, KPI consistency and reconciliation to fact).
- **C059 — VERIFIED for BTS January 2026 slice:** dimensions, flight fact and airline/airport monthly marts execute successfully and reconcile to the validated January slice.
- **C060 — NOT STARTED:** GitHub Actions dbt CI and environment-aware promotion are still future work.
- **Power BI is deferred.** The next active milestone is C061 CDC-to-Fabric compatibility validation, followed by C062–C065 raw landing/canonicalization/reconciliation. BTS multi-month expansion follows after CDC is flowing.

Scope warning: the five-column flight key is only proven unique for January 2026. The successful dbt run does not prove multi-month uniqueness, CI deployment, or Dev/Test/Prod promotion.
