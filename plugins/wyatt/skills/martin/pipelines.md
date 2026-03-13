# Pipelines: Temporal Correctness, Idempotency, Batch/Stream, Observability

## Temporal Correctness

Systems operating on time-varying data must distinguish two time axes:

- **Event time**: when something actually happened (embedded in the data)
- **Processing time**: when the system observed and processed it

Confusing these axes produces **look-ahead bias** in analytical systems and **incorrect aggregations** in stream systems. This is the most dangerous class of silent error because it produces results that appear correct.

**Invariant**: for any computation labeled "as of time T," every data point used must have been observable at or before T. Event time is the gating condition; processing time is metadata.

**Windowing in stream processing**:
- **Tumbling windows**: fixed, non-overlapping. Each event belongs to exactly one window.
- **Sliding windows**: overlapping. An event may belong to multiple windows.
- **Session windows**: dynamic; grouped by periods of activity separated by inactivity gaps.

**Late data**: events always arrive with variable delay. Watermarks define "we believe all events before T have arrived" — events arriving after the watermark are either dropped or trigger window recomputation. Advance watermarks conservatively (accept more latency) to miss fewer events.

**Amendment handling**: when source data is restated (e.g., a filing amendment, a transaction correction), the system must decide: use original or amended? For point-in-time correctness, use original-as-filed. For current correctness, use amended. Document which invariant the system enforces — do not let it drift between pipeline stages.

---

## Idempotency and Exactly-Once Semantics

**At-least-once delivery** is the default for most message systems. The consumer must be idempotent.

**Exactly-once semantics** are not a property of the transport — they are a property of the combination of transport + idempotent consumer + deduplication. Strategies:
- **Idempotency key**: every write carries a unique key; the store deduplicates by key. Crash recovery re-sends; duplicate is ignored.
- **Atomic commit with offset**: write result and advance consumer offset in the same transaction. Requires transactional storage that supports this.
- **Deterministic recomputation**: if the same input always produces the same output, re-running is safe by construction. Batch pipelines should favor this.

**Idempotency invariant**: running a pipeline step N times on the same input must produce the same result as running it once. A step that accumulates state on re-run (e.g., INSERT without deduplication, counter increment) is not idempotent.

**Crash recovery protocol**:
1. Identify which units of work completed (check idempotency keys or output completeness markers)
2. Re-run incomplete units (idempotency ensures safety)
3. Verify output invariants before marking complete

**Bounded partition strategy**: steps that process large datasets must have an explicit partition bound. "Works on a sample" is not sufficient — a job that is O(1) memory on a sample may be O(n) in production. Partition by time range, entity batch, or key range. Document the expected memory envelope per partition.

---

## Batch vs. Stream Processing

**Batch processing** (MapReduce, Spark, dbt):
- Input is bounded, immutable, and fully available at job start
- Computation is deterministic and replayable
- Output replaces prior output
- Failure model: re-run the job on the same input — safe by construction if inputs are immutable
- Good for: historical analysis, feature engineering, model training, large-scale ETL

**Stream processing** (Kafka Streams, Flink, Dataflow):
- Input is unbounded; data arrives continuously
- Must handle late data, out-of-order events, and windowing explicitly
- State must be managed per partition key and recoverable from the log on restart
- Exactly-once requires careful coordination of consumer offsets and output commits
- Good for: real-time metrics, alerting, CDC propagation, event-driven triggers

**Default to batch**: batch ingestion is simpler and more reliable than streaming for most use cases. Don't introduce streaming complexity until batch latency is provably insufficient for the business requirement.

**The Lambda architecture problem**: maintaining separate batch and stream pipelines for the same logic doubles the maintenance burden and guarantees divergence over time. Prefer the Kappa architecture (stream only, with replayable log as input) when stream processing can handle full history reprocessing.

**Change Data Capture (CDC)**: treat database writes as an event stream. The changelog is the source of truth; all derived views are subscriptions. Enables decoupling read and write models (CQRS) and rebuilding any view from scratch by replaying the log.

**Event sourcing**: instead of storing current state, store the full sequence of events that produced it. Current state is a fold over the event log. Benefits: full audit trail, replayability, temporal queries ("what did the system believe at time T?"). Cost: every read requires replaying or caching a snapshot; snapshot management adds operational complexity.

---

## Data Lineage and Observability

**A pipeline that appears to run successfully can still produce wrong outputs.** The most dangerous failures are silent: values shift, null rates climb, distributions change — all without error logs.

**Data lineage**: any output value should be traceable back to its source. Provenance metadata (source record ID, version, processing timestamp) enables:
- Debugging anomalous outputs ("why did this score change?")
- Audit and compliance ("what data was used to make this decision?")
- Impact analysis ("if I fix this upstream bug, what downstream outputs change?")

**Observable invariants** (measure continuously, not spot-checked):
- **Null rates per column**: a column that was 5% null last week and is 40% null today signals a broken upstream. Alert on relative change, not absolute threshold.
- **Row counts per partition**: should be monotonically non-decreasing as data arrives. A sudden drop means deletions or a failed re-run.
- **Output distribution stability**: aggregate distributions (means, percentiles) should be approximately stable between runs absent a known change. Large shifts signal data quality regression.
- **Freshness**: derived outputs should reflect source data within a defined SLA. Stale derived data is a correctness violation even if technically valid.
- **Coverage**: the consumer expects output for a known universe of entities. A re-run that silently drops entities is a coverage regression, not an edge case.

**The end-to-end argument**: no internal component guarantee substitutes for an application-level check that the output is correct. The storage layer guarantees durability; it does not guarantee the data written was valid. Application-level assertions are mandatory.

---

## The Dataflow Architecture

Kleppmann's central argument in DDIA Ch. 12: treat data infrastructure not as a set of isolated systems talking to each other via APIs, but as a unified dataflow graph — systems of record emit events; all derived systems subscribe and maintain their own views.

**The unbundling principle**: a traditional database bundles storage, indexing, query processing, caching, and replication into one system. At scale, each function is better served by a specialized system. The integration primitive that replaces the monolithic database is the **log**: an append-only, ordered sequence of events that every derived system subscribes to independently.

**Log as integration backbone**:
- The system of record writes events to a log (Kafka, Kinesis, Postgres WAL via CDC)
- Derived systems — search indexes, caches, analytics stores, ML feature stores, read replicas — are subscribers to that log
- Each derived system processes the log at its own pace and maintains its own materialized view
- If a derived system fails, is corrupted, or needs to be redesigned, it replays the log from the beginning with new logic

**Architectural consequences**:
- A bug in a derived view does not corrupt the source — fix the transformation, replay the log, replace the view
- New consumers can be added without modifying the producer — the log is the stable interface
- All derived views are eventually consistent with the source by construction
- The log is the source of truth for the sequence of events; derived views are always secondary

**The derived data hierarchy** (Kleppmann's framing):
- **Systems of record**: hold the authoritative version of facts. Normalized, source of truth. When two systems disagree, the system of record wins.
- **Derived data systems**: hold views computed from one or more systems of record. Can always be rebuilt by reprocessing. Optimized for specific read patterns (search, analytics, low-latency lookup).
- Every system in the architecture should be classifiable as one or the other. Ambiguity — a system that is both a system of record and a derived view of something else — is a design smell that produces reconciliation problems.

**Dataflow vs. request/response**:
- In a dataflow system, a write propagates forward through subscriptions automatically. Consumers are updated without polling.
- In a request/response system, the caller pulls data on demand.
- Dataflow is better for: fan-out to many consumers, audit trails, reprocessing historical data, eventual consistency at scale.
- Request/response is better for: low-latency synchronous lookups, operations requiring a confirmed result before proceeding.
