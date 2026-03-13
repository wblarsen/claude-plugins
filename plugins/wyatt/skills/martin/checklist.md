# Architectural Review Checklist and Failure Taxonomy

## Review Checklist

When reviewing any proposed change, identify its type and work through the relevant questions.

### Architectural / Lifecycle Decision
1. Is this decision reversible? What is the migration path if it proves wrong? Irreversible decisions require higher confidence before committing.
2. Does this introduce tight coupling? Are components communicating through stable interfaces (schemas, contracts, APIs) or through internal implementation details?
3. What is the cost impact? Is there a new pipeline, query, or storage pattern with an ongoing cost? Who owns that cost?
4. Does this create a new data contract obligation — either as a producer (something downstream will now depend on this) or a consumer (this now depends on something upstream's schema and freshness)?
5. Does this decision match the team's current capabilities to build, operate, and debug it?

### Schema / Encoding Change
1. Forward and backward compatibility impact? Can old readers read new data? Can new code read old data?
2. What data already exists in the old encoding? What is the migration path?
3. Are required fields being removed? (Never safe without a coordinated migration.)
4. Does the change require a coordinated deploy? (Add fields: deploy readers first. Remove fields: deploy writers first.)

### Storage / Data Model Change
1. Does the data model match the relationship structure? (Tree-shaped, self-contained → document; many-to-many, normalized → relational; highly connected, relationship-first → graph)
2. Does the access pattern match the storage engine's characteristics? (OLTP vs OLAP, point lookup vs scan)
3. What is the expected memory envelope at production scale? "Works on a sample" is not sufficient.
4. Are indexes defined for the access patterns that matter? Are there unused indexes adding write overhead?
5. Does the change invalidate derived views? What must be recomputed, and in what order?

### Replication / Distribution Change
1. What consistency guarantees does the application require? Which anomalies are acceptable?
2. Are reads requiring read-your-own-writes routed to the leader or using synchronous replication?
3. How are conflicts resolved in multi-leader or leaderless configurations?
4. Are fencing tokens used wherever leadership is assumed?

### Any New Aggregation or Join
1. Does it respect event time? Is processing time being used where event time is required?
2. Does it handle NULL correctly? (NULL propagates through arithmetic and window functions — verify this is intended.)
3. Is the result recomputable from immutable inputs, or does it accumulate mutable state?
4. For joins: is the join key unique on both sides? What happens on many-to-many matches?

### Pipeline / Batch Job Change
1. Is the step idempotent? Can it be safely re-run on crash recovery without accumulating state?
2. What is the partition strategy? What is the memory bound per partition?
3. Does the change require downstream recomputation? Which derived views are invalidated?
4. Are inputs immutable at job start? (A job reading a table being written to concurrently is non-deterministic.)

### Stream Processing Change
1. Does the logic handle out-of-order and late events? What is the watermark strategy?
2. Is state managed per partition key? Can it be recovered from the log on restart?
3. Is exactly-once required? What is the idempotency mechanism?
4. What is the state size bound? Unbounded state growth is an operational time bomb.

### Distributed System Change
1. What is the minimum consistency level this operation requires? (Eventual, causal, sequential, linearizable — see `distributed-systems.md`.) Is the chosen system actually providing that level?
2. Does the change require linearizability? (Leader election, distributed lock, uniqueness constraint, at-most-one invariant.) If so, is it backed by a coordination service (ZooKeeper, etcd) rather than a custom implementation?
3. Does the change require consensus? Use an existing coordination service rather than implementing consensus directly.
4. Are fencing tokens used to guard against split-brain?
5. What happens during a network partition? Which side continues to serve, and with what guarantees?
6. Are clocks used for ordering? If so, what is the clock uncertainty bound, and is the decision correct across that uncertainty?

### New Serving Endpoint / Data Contract
1. Is the schema, freshness SLA, quality definition, and coverage expectation documented?
2. Are automated post-load assertions in place to verify the contract?
3. What happens when the contract is violated — does it halt downstream serving or silently propagate?
4. Are all breaking changes coordinated with downstream consumers?

---

## Failure Taxonomy

| Failure class | System response | Acceptable? |
|---------------|----------------|-------------|
| Data arrives late (stream) | Watermark decides: drop or recompute window | Depends on SLA |
| Null value in required field | Signal NULL, trigger fallback or explicit error | Yes |
| Plausible-but-wrong value | Silently corrupts all downstream computations | **Architectural failure** |
| Look-ahead bias in features | Optimistic backtest; production underperformance | **Architectural failure** |
| Non-idempotent step re-run | State accumulates; outputs corrupt | **Architectural failure** |
| Schema drift at ingestion | Downstream transforms break or silently misinterpret | Fix at ingest boundary |
| Replication lag anomaly | User sees stale or inconsistent data | Depends on consistency requirement |
| Partition hot spot | One node saturated; others idle | Operational failure; fix partitioning key |
| Writer-reader race on shared store | Non-deterministic reads during write | Fix with transaction or read-after-write routing |
| Consensus service unavailable | Block until quorum restored; don't proceed | Yes — safety over availability |
| Clock skew between nodes | Ordering based on timestamps is unreliable | Use logical clocks for ordering |
| Contract violation silently propagated | Consumers act on bad data | **Architectural failure** |
| Coverage regression (dropped entities) | Partial output treated as complete | **Architectural failure** |
