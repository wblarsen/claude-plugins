# Distributed Systems: Replication, Partitioning, Transactions, Consensus

## Replication

Replication serves three purposes: fault tolerance, read throughput scaling, and latency reduction. Each purpose has different consistency requirements.

**Leader-based replication**:
- All writes go to the leader; reads can go to followers
- Replication lag creates consistency anomalies:
  - **Read-your-writes**: user writes to leader, reads from follower, sees stale data. Fix: route reads for a user's own data to the leader.
  - **Monotonic reads**: user reads from follower A, then follower B with higher lag → sees data go "backwards." Fix: route each user's reads to the same replica.
  - **Consistent prefix reads**: causal violations — seeing a reply before the question. Fix: causally related writes must go to the same partition.

**Multi-leader / leaderless replication**:
- Higher write availability; concurrent writes create conflicts
- Last-write-wins (LWW) loses data by design — use only for truly idempotent, last-value-wins data
- Conflict resolution is application logic. Version vectors (vector clocks) track causality; siblings require explicit merge

**Invariant**: any read from a replica may be stale. Applications that require read-after-write correctness must route those reads to the leader or use synchronous replication.

---

## Partitioning (Sharding)

Partitioning is necessary when data no longer fits on one machine or when single-machine throughput is insufficient.

**Range partitioning**: keys sorted, ranges assigned to partitions. Enables efficient range queries. Risk: hot spots if writes cluster at one end (e.g., timestamps → all recent writes to one partition). Mitigation: add a random prefix to hot keys, then aggregate on read.

**Hash partitioning**: consistent hashing distributes load evenly. Loses range query efficiency. Good for uniform key distributions.

**Secondary indexes on partitioned data**:
- **Local secondary index** (scatter-gather): each partition indexes only its own data. Reads must query all partitions and merge. Simple to write; expensive to read across partitions.
- **Global secondary index**: writes must update the index partition (may be remote). Reads are efficient. Harder to keep consistent — often eventually consistent.

**Hot spot invariant**: if one key receives disproportionate traffic, hash partitioning does not help — the hot key always lands on one partition. Identify hot keys explicitly and distribute writes (append a random suffix, then aggregate on read).

**Rebalancing**: adding/removing nodes triggers data movement. Fixed number of pre-split partitions avoids rebalancing logic complexity. Dynamic partitioning splits large partitions automatically but requires range-aware coordination.

---

## Transactions and Isolation

Transactions exist to hide the fact that concurrent processes and partial failures are happening. The isolation level determines which anomalies remain visible.

**Isolation levels** (weakest to strongest):

| Level | Prevents | Allows |
|-------|----------|--------|
| Read uncommitted | — | Dirty reads, non-repeatable reads, phantoms |
| Read committed | Dirty reads | Non-repeatable reads, phantoms, write skew |
| Snapshot isolation (MVCC) | Dirty reads, non-repeatable reads | Write skew, phantoms |
| Serializable | All anomalies | — |

**Critical anomalies**:
- **Dirty read**: reading data from a transaction that hasn't committed yet. Avoided at read committed.
- **Write skew**: two transactions read the same data, make a decision based on it, and each writes a different object — but together they violate an invariant neither checked. *Example: both doctors go off-call because each sees the other is on-call.* Snapshot isolation does NOT prevent this.
- **Phantom read**: a transaction reads a set of rows matching a condition; another transaction inserts/deletes rows matching that condition; the first transaction re-reads and gets different results.

**Serializable implementations**:
- **Two-phase locking (2PL)**: readers block writers, writers block readers. Throughput limited; deadlock detection required.
- **Serializable Snapshot Isolation (SSI)**: optimistic — transactions proceed without blocking, aborted if serialization conflict detected on commit. Better throughput under low contention.

**Invariant**: if you rely on a condition being true in order to proceed with a write, and another transaction could change that condition concurrently, you need at minimum `SELECT FOR UPDATE` or a serializable isolation level.

---

## Consistency Spectrum

Consistency is not binary. Between "anything goes" and "perfectly consistent" there is a spectrum of models, each with different cost and guarantee trade-offs. Identify the minimum level your application actually requires before choosing a system.

| Level | Guarantee | Cost |
|-------|-----------|------|
| **Eventual consistency** | All replicas converge to the same value eventually, given no new writes | Lowest — any replica can serve any read |
| **Causal consistency** | Operations that are causally related are seen in causal order by all nodes. Concurrent operations may be seen in different orders | Medium — causal dependencies must be tracked (version vectors) |
| **Sequential consistency** | All operations appear to execute in some total order that is consistent with the order seen by each individual process | High — requires coordination, but not necessarily a single leader |
| **Linearizability** | All operations appear instantaneous and in real-time order — reads always return the most recent write | Highest — requires leader/quorum acknowledgment on every operation |

**Causal consistency** is the strongest model achievable without coordination across partitions. It prevents anomalies like "seeing a reply before the question" while remaining available during network partitions. Version vectors (vector clocks) track the causal dependency graph.

**The selection principle**: do not pay for a stronger consistency model than your invariants require.
- "Users should eventually see each other's updates" → eventual consistency
- "A user must see their own writes" → read-your-own-writes (a session-level guarantee, not a global one)
- "Causally related events must appear in order" → causal consistency
- "At most one node may hold this lock" → linearizability

**Invariant**: every operation that crosses a consistency boundary (e.g., a read from an eventually-consistent replica used to make a decision that is then written to a linearizable store) must be explicitly reasoned about. The weakest link in the chain determines the effective consistency of the application.

---

## Linearizability

Linearizability is a recency guarantee on individual operations: a linearizable system appears as if there is exactly one copy of the data, and every read returns the most recently written value.

**Linearizability vs. serializability** — these are orthogonal properties that are frequently confused:
- **Serializability**: a transaction isolation guarantee. Concurrent transactions produce a result equivalent to *some* serial execution. Applies to multi-object, multi-operation transactions.
- **Linearizability**: a single-object recency guarantee. A read always returns the most recently written value, regardless of which replica serves it. Applies to individual operations.
- A system can be serializable without being linearizable: snapshot isolation is serializable (no anomalies across transactions) but allows reads of stale snapshots.
- A system can be linearizable without being serializable: a single-object CAS register is linearizable but has no concept of multi-object transactions.
- **Strict serializability** is both: transactions are serializable and each operation also appears instantaneous relative to wall clock time.

**When linearizability is required**:
- Leader election: all nodes must agree on exactly one leader. Requires a linearizable write (only one node can succeed on a compare-and-set).
- Distributed locks: acquiring a lock must be linearizable — two nodes cannot simultaneously believe they hold it.
- Uniqueness constraints: enforcing "no two users share the same username" requires a linearizable check-then-write.
- Any invariant of the form "at most one X may be true at a time" requires linearizability.

**Cost of linearizability**: the leader (or a quorum) must be consulted for every read. Under a network partition, the minority side of a linearizable system must stop serving rather than return potentially stale data. This is the CAP tradeoff: linearizability = consistency; partition tolerance requires choosing one.

**Invariant**: if your application requires "read the latest written value" or "only one node may do X at a time," you need linearizability. If you only need "reads reflect writes from the same session," read-your-own-writes consistency is sufficient and far cheaper.

---

## Distributed Systems Realities

Distributed systems do not behave like local systems. These are not edge cases — they are the steady-state operational environment.

**Unreliable networks**: packets are lost, delayed, reordered. A request with no response is indistinguishable from a slow response. Timeout ≠ failure — the operation may have completed. Design operations to be retried safely via idempotency keys.

**Unreliable clocks**:
- **NTP drift**: system clocks drift and are corrected in jumps. Timestamps from different nodes are not directly comparable.
- **Monotonic vs wall clock**: use monotonic clocks for measuring elapsed time; wall clocks for points in time. Never compare wall clock timestamps across nodes to determine ordering.
- **Event ordering without clocks**: use Lamport timestamps or vector clocks to track causality. Happens-before is detectable; concurrent events are not ordered.

**Partial failures**: a node may be alive but slow, or a disk may accept writes but return garbage. Crash-stop faults are the common case; Byzantine faults (nodes actively lying) require explicit tolerance design.

**Fencing tokens**: when a node believes it's the leader (but isn't), writes it makes must be rejected by storage. Solution: every lease/lock issues a monotonically increasing token; storage rejects writes with stale tokens. Never rely on a node's self-assessment of leadership.

**The truth is defined by the majority**: a node isolated from the network cannot distinguish its own failure from a network partition. Quorum-based systems require majority acknowledgment; a partitioned minority must stop accepting writes.

---

## Consensus and Coordination

Distributed consensus solves: how do multiple nodes agree on a single value when messages can be delayed or lost?

**Uses requiring consensus**: leader election, distributed locks, atomic broadcast, linearizable compare-and-set.

**Consensus algorithms** (Paxos, Raft, Zab): guarantee safety (never return inconsistent results) but not liveness (may not return during partition). ZooKeeper and etcd expose consensus as a service; prefer using them over implementing consensus directly.

**Total order broadcast**: all nodes receive all messages in the same order. Equivalent to consensus. Enables replicated state machines — any deterministic computation that processes messages in the same order on all nodes will converge to the same state.

**Epoch numbers / fencing tokens**: every leadership period has a monotonically increasing epoch. Any node acting on an old epoch is fenced — its writes are rejected. This prevents split-brain from two nodes that both believe they are the leader.

**Single-writer constraint**: some storage systems (DuckDB, SQLite, many file-based stores) are architected for one writer. This is not a limitation to route around — it is a design parameter. Parallelism must happen before data enters or after it exits the single-writer bottleneck.
