# Data Contracts — Governance Rules

Contracts are versioned and validated against observed source data. Do not turn optional external fields
into mandatory fields without evidence.

## Contract requirements
Each contract must define:
- contract name and semantic owner;
- version and compatibility policy;
- field name, logical type, physical type and description;
- required/optional and nullable semantics;
- key definition and uniqueness scope;
- timestamp timezone and precision;
- accepted values and units;
- source lineage and licence;
- PII/confidentiality classification;
- evolution and deprecation policy;
- producer and consumer expectations.

## Initial contracts to create after profiling
- `bts_flight_performance`
- `ourairports_airport`
- `ourairports_runway`
- `noaa_metar_observation`
- `noaa_taf_forecast`
- `operational_flight`
- `flight_domain_event`
- `outbox_event`

## Compatibility policy draft
- Additive optional fields: generally backward-compatible.
- Removing or renaming fields: breaking; require versioning/migration.
- Narrowing types or changing semantics: breaking even if field name is unchanged.
- Enum expansion: consumer-dependent; explicitly test unknown values.
- Timestamp semantics/timezone changes: breaking.
- Never silently reinterpret a field.

## Quality dimensions
Completeness, validity, uniqueness, consistency, timeliness, referential integrity and reconciliation.
