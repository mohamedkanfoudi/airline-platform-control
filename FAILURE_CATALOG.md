# Failure Catalog — Planned Scenarios

Status values: PLANNED, DESIGNED, IMPLEMENTED, VERIFIED, DEFERRED. All scenarios start PLANNED.

| ID | Area | Failure scenario | Required proof |
|---|---|---|---|
| F-001 | CDC | Duplicate delivery | Exactly one correct business state after replay |
| F-002 | CDC | Out-of-order updates | Version/sequence rules prevent state regression |
| F-003 | CDC | Connector restart | Resume without loss; duplicates handled |
| F-004 | CDC | Source outage | Capture resumes and source/target reconcile |
| F-005 | Outbox | Publisher/broker outage | Committed outbox events eventually publish |
| F-006 | Schema | Additive schema change | Compatible consumer continues |
| F-007 | Schema | Breaking rename/type change | Failure is detected and controlled |
| F-008 | Streaming | Late event | Defined watermark/late-data policy is enforced |
| F-009 | Streaming | Checkpoint restart | State and output recover as designed |
| F-010 | Streaming | Backpressure/skew | Lag and resource behavior measured |
| F-011 | Backfill | Interrupted backfill | Safe resume without gaps or duplicates |
| F-012 | Backfill | Backfill overlaps live CDC | Boundary reconciliation proves final correctness |
| F-013 | Data quality | Missing/duplicate source month | Completeness checks prevent false success |
| F-014 | Reference | Unknown airport code | Quarantine/unknown-member policy works |
| F-015 | Weather | API outage/rate limit | Retry/backoff and stale-data policy work |
| F-016 | Security | Unauthorized tenant read | Access denied and audit evidence captured |
| F-017 | Security | Secret accidentally logged | Detection/prevention and rotation runbook work |
| F-018 | Operations | Freshness SLO breach | Alert fires with useful context |
| F-019 | Performance | Skew/shuffle explosion | Baseline and optimized measurements recorded |
| F-020 | Concurrency | Conflicting concurrent writes | Retry/isolation strategy preserves correctness |
| F-021 | Deployment | Failed release | Rollback restores prior working version |
| F-022 | DR | Region/service outage | RPO/RTO measured in a tested recovery |

For each implemented scenario, add a detailed record in `docs/scenarios/` with setup, injection,
expected result, telemetry, diagnosis, recovery, verification and lessons.
