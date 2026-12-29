# CDC-to-Fabric Integration — Working Plan

**Status:** Not implemented. This is the active next workstream.  
**Last updated:** 2026-12-29  
**Implementation repository:** https://github.com/mohamedkanfoudi/airline-operations-data-platform

## Goal

Move synthetic operational flight events from the existing local CDC stack into Microsoft Fabric, preserving event identity, source metadata, aggregate ordering and replayability. The first deliverable is a thin, observable raw event landing in OneLake. Build canonical operational models only after raw delivery is proven.

This stream is synthetic operational data. It must remain clearly separate from historical BTS US domestic on-time records.

## Existing source path (implemented and locally exercised)

`PostgreSQL 16 (outbox_events)` → `Debezium PostgreSQL connector 2.7` → `Redpanda Kafka API` → `Python consumer`

The Python consumer currently applies supported events to a PostgreSQL CQRS projection with database-backed event idempotency, aggregate-version validation, offset commit after database processing, retry/dead-letter/replay support. The local consumer is not the Fabric bridge.

## Existing outbox contract and local topology

The committed outbox table in the implementation repository's `source-database/migrations/001_operational_core.sql` contains `event_id`, `aggregate_type`, `aggregate_id`, `aggregate_version`, `event_type`, `schema_version`, `payload` and `created_at` (plus `published_at`). The local consumer subscribes by default to `airline.public.outbox_events` and currently applies `FlightCreated` and `FlightStatusChanged`; unsupported event types are recorded as ignored by the local projection consumer. Fabric raw landing should preserve all event types and raw envelopes, not inherit the local consumer's supported-event filter.

Docker Compose exposes Redpanda externally on `localhost:19092` and internally to containers on `redpanda:9092`. Debezium Connect exposes its REST API on `localhost:8083`. These are local development endpoints, not public cloud endpoints. The Debezium connector has been configured/exercised locally, but a reproducible connector registration/configuration artifact is not currently present in the tracked implementation repository tree.

## Important unknown: Fabric ingress

No bridge has been selected or proven. Do not assume Fabric can reach a developer's localhost Redpanda broker, and do not assume a direct Redpanda-to-Eventstream path is available in the user's tenant.

C061 must compare only tenant-supported candidates, which may include:
- A supported Kafka-compatible source/connector exposed by the Fabric tenant.
- A managed broker/relay such as Azure Event Hubs, if supported and cost-acceptable.
- A small controlled relay/forwarder that consumes Redpanda and writes to a supported Fabric ingress/API.
- A batch micro-batch export path as a fallback if a true streaming ingress is unavailable or unaffordable.

For each candidate, record: tenant availability, network path, authentication/identity, schema support, partition/key semantics, ordering, checkpointing, replay, throughput/latency limits, operational burden and estimated cost. Do not create resources until the cost and approval gate is satisfied.

## Target logical flow (transport remains a decision)

`PostgreSQL outbox` → `Debezium` → `Redpanda` → `selected secure bridge` → `Fabric raw landing` → `canonical operational events` → `reconciliation / analytical model`

The first implementation should preserve the original Debezium event envelope rather than prematurely flattening away source metadata. At minimum retain:
- event_id, aggregate_type, aggregate_id, aggregate_version, event_type, payload;
- source topic, partition and offset when available;
- Debezium operation/source metadata and source commit timestamp when available;
- Fabric ingestion timestamp, ingestion/run identifier and raw payload;
- schema/contract version where available.

Keep event time, source commit time, broker time and Fabric ingestion time distinct.

## Correctness rules

- Use event_id for deduplication and aggregate_version for per-aggregate ordering.
- Do not use wall-clock timestamps as the ordering key.
- Preserve unknown event types in raw landing; do not silently discard them.
- Make downstream writes idempotent so bridge retries/replays do not create duplicate logical events.
- Use at-least-once delivery with idempotent effects; do not claim global exactly-once.
- Define how deletes/tombstones and schema changes are represented before production use.
- Reconcile event counts and latest aggregate versions between source and Fabric for a bounded test window.
- Do not mix synthetic operational events with BTS historical flight facts without an explicit, documented integration key and semantics.

## Phased work

### C061 — compatibility spike (next task)
1. Inspect the committed Docker Compose, outbox migrations, Debezium setup evidence, consumer configuration and event payload contract.
2. Inspect the actual Fabric tenant/workspace capabilities and supported ingress options available to the user.
3. Test network reachability and authentication using the smallest non-production event.
4. Verify event key, envelope/schema, ordering, checkpoint/replay and duplicate behavior.
5. Estimate cost and record a decision (selected option, rejected options, limitations and rollback/cleanup plan).
6. Stop before provisioning paid resources unless explicitly approved.

**Acceptance:** a written decision record and a minimal connectivity proof using a supported tenant path, or a documented blocker with the next viable alternative.

### C062–C063 — bridge and raw landing
- Version-control bridge configuration and deployment instructions; keep credentials outside Git.
- Forward source events without losing the original envelope.
- Land append-only raw records in OneLake with source and ingestion metadata.
- Record counts, offsets/checkpoints and ingestion freshness.

### C064–C065 — canonicalization and correctness
- Parse supported event types into canonical operational event records.
- Retain malformed/unknown events with a status and reason; do not silently drop them.
- Deduplicate by event_id and validate aggregate_version progression.
- Test controlled restart/replay and reconcile source vs Fabric by event ID/count/version.
- Keep rollback/failure-injection suites outside this immediate scope unless a concrete defect or integration dependency requires one.

### C066 — operational analytical model
- Define separate event-history and current-state grains.
- Build a first operational Gold model only after the raw and canonical paths reconcile.
- Keep operational synthetic metrics clearly labelled and separate from BTS history.

## After CDC: historical BTS expansion

Once the CDC path is flowing:
1. Implement C026 monthly download manifest and immutable raw landing.
2. Implement C027 restartable/idempotent monthly loader.
3. Add further BTS months as inserts/partitions without overwriting prior source snapshots.
4. Revalidate `flight_date + carrier + flight_number + origin + destination` across the full multi-month data.
5. Update Silver and dbt facts/dimensions/marts for multi-month dates and incremental behavior only after key/grain validation.
6. Reconcile source, Bronze, Silver, fact and marts by month.

Power BI remains postponed until CDC and historical expansion are stable.

## Cost and security gates

- Existing Fabric workspace: `My workspace`; Lakehouse: `airline_lakehouse`.
- No F2 capacity, Eventhouse, Eventstream or other paid resource is approved by the current project state.
- No secrets, PATs, connection strings or private payloads in Git.
- Use supported identity/secret mechanisms; do not hardcode credentials.
- Stop and ask for approval before any paid capacity or cloud resource is provisioned.

## Resume checklist

At the beginning of a session, inspect the actual implementation repository files rather than relying only on this plan:
- `docker-compose.yml`
- `source-database/migrations/001_operational_core.sql` through `005_dead_letter_claim_recovery.sql`
- `consumer/src/consumer.py` and `consumer/src/replay_dead_letter.py`
- `fabric/notebooks/nb_01_bronze_ingestion.ipynb` and `nb_02_silver_quality.ipynb`
- `fabric/docs/DBT_GOLD_CHECKPOINT.md`
- current Git commit history and any newer user-provided Fabric execution evidence.

Then continue with C061. Do not begin Power BI or multi-month BTS work first.
