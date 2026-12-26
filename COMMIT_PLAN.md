# Commit Plan — Source Validation Only

No implementation commits are authorized yet. The initial commits establish documentation and prove
that the chosen data sources are accessible and understood.

| Commit | Type | Objective | Acceptance evidence |
|---|---|---|---|
| C001 | DOCS | Initialize control and project repositories with README, charter and state | Both repos have correct purpose, visibility and links |
| C002 | DOCS | Record source register and source terms | Official source URLs, licence/terms and limitations captured |
| C003 | TEST/DOCS | Validate BTS monthly download path with one representative month | Downloaded archive, checksum, extraction success, header and row count recorded; no bulk multi-year ingestion |
| C004 | TEST/DOCS | Profile BTS schema and candidate flight grain | Full header inventory, types, null profile, duplicate analysis, date coverage and candidate key report |
| C005 | TEST/DOCS | Validate OurAirports files | Headers, row counts, PK/FK checks, null profile and code coverage report |
| C006 | TEST/DOCS | Validate NOAA API and sample schemas | METAR and TAF sample payloads, OpenAPI schema references, rate/retention constraints recorded |
| C007 | DOCS | Confirm data dictionary and contracts v0.1 | Observed fields separated from proposed fields; unresolved semantics listed |
| C008 | DOCS | Approve source scope and data volume plan | Accepted/deferred source decisions and realistic record estimate |
| C009 | DOCS | Approve architecture baseline and ADR list | Signed-off source boundaries, grain, time semantics and technology decision backlog |

## Source-validation commit protocol
For each source, record:
1. retrieval date/time and exact URL;
2. source file/API version and checksum;
3. sample size and row count;
4. actual schema and types;
5. null, duplicate, range and key profile;
6. download/API constraints;
7. source terms and attribution;
8. decision and unresolved risks.

Do not commit bulk datasets. Keep small synthetic fixtures only if licensing permits and size is reasonable.
Do not commit credentials, access tokens, or raw data containing personal information.

## After source validation
The later implementation roadmap will use separate FEAT, TEST, FIX, PERF, INFRA and DOCS commits.
Every major capability should have failure injection, diagnosis, recovery, regression tests and evidence.
