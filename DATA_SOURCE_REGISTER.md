# Data Source Register

Sources are accepted only after validation evidence is recorded. Re-check terms and availability before each major release.

| ID | Source | Role | Access | Retention / cadence | Known constraints | Current status |
|---|---|---|---|---|---|---|
| SRC-01 | BTS Reporting Carrier On-Time Performance | Historical flight performance | Monthly CSV/ZIP via TranStats PREZIP | Monthly; historical from 1987 | US domestic reporting-carrier coverage; key uniqueness and semantics require profiling | January 2026 file staged locally; profile pending |
| SRC-02 | OurAirports | Airport/runway/country/region reference | Public CSV downloads / GitHub mirror | Updated as source data changes | Public domain; no accuracy or fitness guarantee | Five CSV snapshots staged locally; profile pending |
| SRC-03 | NOAA Aviation Weather Center | METAR/TAF enrichment | Public REST API | Limited recent API history | Rate limits, scoped queries, short API history | Optional; deferred beyond Fabric MVP |
| SRC-04 | Synthetic PostgreSQL operations DB | CDC/event source | Locally generated data | Controlled by project | Synthetic, not real airline operational data | Mandatory; local CDC path exercised |

## Source validation evidence required
For each source record:
- exact URL and retrieval date/time;
- source terms/licence statement;
- file/API format and encoding;
- observed headers/field names;
- sample payload and checksum (small samples only);
- row count and date range;
- null/duplicate/key profile;
- update frequency and historical retention;
- rate limits/download constraints;
- known quality limitations;
- decision: accept, defer or reject.

## Core source links
- BTS table profile: https://www.transtats.bts.gov/TableInfo.asp?QO_fu146_anzr=b0-gvzr&gnoyr_VQ=FGJ
- BTS field list: https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ
- BTS monthly pre-zipped archive listing: https://www.transtats.bts.gov/PREZIP/
- BTS download selector: https://transtats.bts.gov/DL_SelectFields.aspx?QO_fu146_anzr=b0-gvzr&gnoyr_VQ=FGJ
- OurAirports downloads: https://ourairports.com/data/
- OurAirports dictionary: https://ourairports.com/help/data-dictionary.html
- OurAirports maintained data repository: https://github.com/davidmegginson/ourairports-data
- NOAA API docs: https://aviationweather.gov/data/api/
- NOAA product information: https://aviationweather.gov/help/data/
