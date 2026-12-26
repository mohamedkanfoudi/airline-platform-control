# Project State

**As of:** 2026-12-26  
**Status:** Planning / source-validation preparation  
**Implementation started:** No  
**Azure budget noted:** approximately USD 180 (must be reconfirmed before spend)

## Repositories
- Control: https://github.com/mohamedkanfoudi/airline-platform-control (intended private)
- Implementation: https://github.com/mohamedkanfoudi/airline-operations-data-platform (user specified public)

## Agreed project principles
- One coherent airline operations platform, not disconnected tool demos.
- Senior-level failure engineering is a core deliverable.
- Commit-driven development with implementation, failure injection, fix/recovery, tests and evidence.
- Local-first and cost-conscious; cloud provisioning only after explicit approval.
- No implementation yet.

## Selected source candidates
1. BTS Reporting Carrier On-Time Performance: primary historical flight data.
2. OurAirports CSV datasets: airport/runway/country/region reference data.
3. NOAA Aviation Weather Center: optional current METAR/TAF enrichment; API database exposes up to previous 30 days.
4. Synthetic PostgreSQL operational system: CDC, event sourcing, CQRS and transactional outbox test source.

## Important corrections / cautions
- BTS data is US domestic non-stop reporting-carrier data, not global flight coverage.
- BTS TranStats provides monthly downloads; large multi-year downloads may be constrained. Validate individual month downloads and volume before committing to a multi-year target.
- BTS has a large historical catalog (over 236 million records reported in the table profile); this does not mean our chosen period or download method will automatically yield the target scale.
- OurAirports is public domain but explicitly provides no accuracy/fitness guarantee.
- NOAA's API database retention is limited to the previous 30 days; snapshots must be persisted by our platform if longer history is needed.
- OpenSky historical access is not selected as a core dependency because eligibility/licensing can restrict access.
- No source schemas are considered final until actual downloaded files/API responses are profiled.

## Next action
Execute source-validation commits C001–C006 as documented in `COMMIT_PLAN.md`. No pipeline implementation.
