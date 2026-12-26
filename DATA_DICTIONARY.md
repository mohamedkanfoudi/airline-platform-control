# Data Dictionary — Initial Candidate Inventory

**Important:** This is a planning dictionary, not a finalized source schema. Confirm exact headers,
types, nullability and semantics from actual source samples in source-validation commits.

## BTS — candidate curated fields
| Field | Candidate type | Meaning / validation notes |
|---|---|---|
| Year | INT | Source year |
| Quarter | INT | Quarter |
| Month | INT | Month number |
| DayofMonth | INT | Day of month |
| DayOfWeek | INT | Source weekday coding |
| FlightDate | DATE | Flight operating date; source format may be YYYY-MM-DD or YYYYMMDD depending export |
| Reporting_Airline | STRING | Reporting carrier code; code history matters |
| DOT_ID_Reporting_Airline | INT | DOT carrier identifier |
| Flight_Number_Reporting_Airline | STRING | Preserve leading zeros and source formatting |
| Tail_Number | STRING | Aircraft registration; nullable |
| OriginAirportID | INT | BTS airport identifier |
| Origin | STRING | Origin airport code |
| DestAirportID | INT | BTS airport identifier |
| Dest | STRING | Destination airport code |
| CRSDepTime | INT/STRING | Scheduled local departure clock value; profile malformed/2400 values |
| DepTime | INT/STRING | Actual local departure clock value; nullable |
| DepDelay | DOUBLE | Departure delay; source semantics and nulls matter |
| DepDelayMinutes | DOUBLE | Non-negative delay minutes field |
| CRSArrTime | INT/STRING | Scheduled local arrival clock value |
| ArrTime | INT/STRING | Actual local arrival clock value |
| ArrDelay | DOUBLE | Arrival delay; nullable |
| ArrDelayMinutes | DOUBLE | Arrival delay minutes |
| Cancelled | DOUBLE | Cancellation indicator; verify encoding |
| CancellationCode | STRING | Cancellation code; nullable |
| Diverted | DOUBLE | Diversion indicator; verify encoding |
| ActualElapsedTime | DOUBLE | Actual elapsed minutes |
| AirTime | DOUBLE | Airborne minutes |
| Distance | DOUBLE | Reported distance; units documented by BTS |
| TaxiOut | DOUBLE | Taxi-out minutes |
| TaxiIn | DOUBLE | Taxi-in minutes |
| CarrierDelay | DOUBLE | Carrier-attributed delay minutes |
| WeatherDelay | DOUBLE | Weather-attributed delay minutes |
| NASDelay | DOUBLE | National Aviation System delay minutes |
| SecurityDelay | DOUBLE | Security delay minutes |
| LateAircraftDelay | DOUBLE | Late-aircraft delay minutes |

Retain the complete selected source export in Bronze. Curated schemas should be versioned separately.
Do not hardcode a guessed primary key. Profile candidate natural keys and duplicates first.

## OurAirports — datasets and key fields
| File | Important fields | Notes |
|---|---|---|
| airports.csv | id, ident, type, name, latitude_deg, longitude_deg, elevation_ft, continent, iso_country, iso_region, municipality, scheduled_service, gps_code, iata_code, local_code | `id` is internal stable identifier; `ident` is interoperability identifier |
| runways.csv | id, airport_ref, airport_ident, length_ft, width_ft, surface, lighted, closed, le_ident, le_latitude_deg, le_longitude_deg, he_ident, he_latitude_deg, he_longitude_deg | Airport reference points to airports.id |
| airport-frequencies.csv | id, airport_ref, airport_ident, type, description, frequency_mhz | Airport reference points to airports.id |
| countries.csv | id, code, name, continent, wikipedia_link, keywords | Reference data |
| regions.csv | id, code, local_code, name, continent, iso_country, wikipedia_link, keywords | Reference data |

Confirm exact current headers using the downloaded CSV header row and official dictionary.

## NOAA METAR — normalized candidate fields
- station_id: STRING
- observation_time: TIMESTAMP (UTC)
- receipt_time: TIMESTAMP (UTC, platform generated)
- latitude / longitude: DOUBLE where provided
- temp_c / dewp_c: DOUBLE nullable
- wind_dir_degrees: INT nullable
- wind_speed_kt / wind_gust_kt: DOUBLE nullable
- visibility_statute_mi: DOUBLE nullable
- altim_in_hg: DOUBLE nullable
- raw_observation: STRING
- raw_payload: JSON
- ingested_at: TIMESTAMP (UTC)

## NOAA TAF — normalized candidate fields
Preserve raw JSON and normalize station identifier, issue time, valid-from, valid-to, forecast periods,
wind, visibility, cloud layers and weather phenomena only after inspecting actual OpenAPI schemas.
TAF is a forecast product; do not model it as an observed METAR.

## Synthetic operational source — planned tables
- flights: current aggregate state, version and updated timestamp.
- flight_events: append-only domain events, event sequence and schema version.
- outbox_events: transactional outbox records written in the same DB transaction as business changes.
- flight_status_projection: CQRS read model derived from events.

These tables are not implemented yet. Their DDL and constraints are an architecture deliverable after source validation.
