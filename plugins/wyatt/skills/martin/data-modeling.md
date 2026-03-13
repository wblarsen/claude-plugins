# Data Modeling: Models, Encoding, and Storage

## Data Models and Query Languages

The data model is the most consequential early architectural decision: it determines what queries are natural, what queries are awkward, and what relationships can be expressed at all.

**Relational model** (PostgreSQL, MySQL, SQLite):
- Data organized as relations (tables) with typed rows and columns
- Schema enforced at write time — invalid types and constraint violations are rejected immediately
- Join support is first-class; many-to-many relationships are natural
- Good for: normalized data, complex many-to-many relationships, strong consistency requirements, mixed read/write OLTP workloads

**Document model** (MongoDB, CouchDB, DynamoDB):
- Data stored as self-contained documents (JSON/BSON); schema is implicit, enforced by the application
- Locality advantage: a document read returns the full object in one operation — no joins required for tree-shaped data
- Poor fit for many-to-many relationships: joins require multiple round-trips or denormalization, which produces update anomalies when the same fact is stored in multiple places
- Schema-on-read: invalid data is not rejected at write time; errors surface in reads or downstream computations
- Good for: self-contained, tree-structured records; variable schema across records; high write throughput with denormalized access patterns

**Graph model** (Neo4j, Amazon Neptune; or adjacency lists in relational):
- Vertices and edges; edges are first-class objects with properties
- Natural for highly connected data where the relationships are as important as the entities
- Cypher (Neo4j), SPARQL (RDF triple-stores): query languages designed around traversal, not tabular results
- Good for: social graphs, fraud detection, recommendation engines, knowledge graphs, any domain where "N hops from this node" is a common query

**Model selection invariant**: choose based on the dominant relationship structure in the data.
- Mostly tree-structured, self-contained records → document
- Many-to-many relationships, shared entities, normalization required → relational
- Relationships are the primary query target, highly connected, variable depth → graph
- Mixing models without explicit justification produces systems that are awkward everywhere

**Schema flexibility tradeoff**:
- Schema-on-write (relational): errors caught early, data always valid, migrations are explicit and coordinated — but require upfront schema design
- Schema-on-read (document): flexible for evolving schemas, but invalid data accumulates silently; the application becomes the schema enforcer
- For systems requiring auditability or correctness guarantees, schema-on-write is strongly preferred

**Declarative vs. imperative queries**: SQL and Cypher are declarative — specify what, not how. The query optimizer determines execution order and can improve it without changing application code. Imperative code (application-level loops, MapReduce) specifies how, forfeiting optimizer benefits and parallelization opportunities. Prefer declarative where the engine supports it.

---

## Encoding and Schema Evolution

Data outlives code. Every schema will need to change. Design for evolution from the start.

**Compatibility directions**:
- **Forward compatibility**: new code can read data written by old code (readers tolerate unknown fields)
- **Backward compatibility**: old code can read data written by new code (old readers see only known fields)

**Encoding tradeoffs**:
- **JSON/XML/CSV**: human-readable, schema-optional, poor type system, no binary efficiency. Schema-on-read means errors surface late.
- **Avro**: schema required for reading; writer schema stored with data or negotiated at connect time. No field tags — most compact. Excellent for long-lived logs.
- **Thrift/Protobuf**: field tags are the schema. Add fields only with new tags; never reuse tags. Optional fields can be removed; required fields cannot.

**Schema evolution rules** (apply regardless of encoding):
- Adding a field: backward-compatible if optional/has default. Forward-compatible automatically.
- Removing a field: backward-compatible only if the field was optional. Never remove a required field without a migration.
- Changing a field's type: dangerous. Changing int32 → int64 is safe in Protobuf/Avro; crossing incompatible types is not. Always verify reader behavior on old encoding.
- Renaming a field: equivalent to remove + add. Breaks backward compat unless aliases are supported (Avro has this).

**Silent corruption risk**: a type change that appears valid (e.g., float interpreted as int) produces plausible-but-wrong values. These are harder to catch than crashes.

**Coordinated deploy order**: when adding a field, deploy readers before writers (old readers must tolerate the new field). When removing a field, deploy writers before readers (stop writing it before readers depend on its absence).

---

## Storage and Retrieval Characteristics

Match the storage engine to the workload. Choosing wrong produces silent performance regressions.

**B-tree engines** (PostgreSQL, MySQL InnoDB, SQLite):
- Reads are fast; pages cached efficiently
- Writes update pages in-place → write amplification on small writes
- Durable by design (WAL); crash-safe
- Good for OLTP: random point lookups, small updates, transactions

**LSM-tree engines** (LevelDB, RocksDB, Cassandra):
- Writes are fast (sequential, append-only); reads can be slower (compaction lag)
- Write amplification during compaction; read amplification on lookups pre-compaction
- Compaction must keep up with write rate or read performance degrades unboundedly
- Good for write-heavy workloads, time-series, append-dominant patterns

**Column-oriented storage** (Parquet, DuckDB, Redshift, BigQuery):
- Reads only the columns needed; excellent compression (similar values together)
- Writes expensive (must update all column files)
- Good for OLAP: aggregations over large datasets, analytics, ML feature stores

**In-memory storage** (Redis, Memcached):
- Not necessarily faster for large data (OS page cache is also fast); the advantage is richer data structures and predictable latency
- Durability requires explicit WAL or snapshotting
- Good for ephemeral caches, session state, pub/sub, counters

**OLTP vs OLAP access patterns**:
- OLTP: small number of rows per query, keyed access, frequent small writes, user-facing latency requirements
- OLAP: large scans over many rows, aggregations, infrequent bulk writes, analyst/batch latency tolerance
- A system trying to serve both will serve neither well. Consider a read replica, materialized view, or separate warehouse for analytics.

**Analytical schema design (star and snowflake schemas)**:
- OLAP workloads call for denormalized schemas optimized for aggregation, not normalized schemas optimized for update correctness
- **Star schema**: a central **fact table** (one row per event — a sale, a click, a log entry) surrounded by **dimension tables** (one row per entity — product, customer, date, geography). Fact tables are wide and tall; dimension tables are narrow and short. Joins radiate outward from the fact table like a star
- **Fact table design**: facts are immutable measurements. Each row captures what happened, when, and foreign keys into every relevant dimension. Additive measures (revenue, count, duration) are the norm; store raw values, not pre-aggregated summaries
- **Dimension tables**: denormalized by design. Store all descriptive attributes of an entity in one wide row — redundancy is acceptable because dimensions are small relative to facts and updates are infrequent
- **Snowflake schema**: dimensions are further normalized into sub-dimensions (e.g., a product dimension that references a brand dimension that references a category dimension). Saves storage; costs query complexity. Star is usually preferred for analyst ergonomics
- **Slowly changing dimensions (SCDs)**: when a dimension attribute changes (a customer moves, a product is re-categorized), decide: overwrite (no history), add a new row with a version key (full history), or add before/after columns (limited history). The choice determines whether historical fact rows report the attribute value at time-of-event or today's value
- **Invariant**: OLAP schema correctness means every fact row can be fully described by joining its dimensions. A fact row with a broken or missing dimension foreign key is a data quality failure

**Index design**:
- An index speeds reads at the cost of write overhead (the index must be maintained on every write)
- Index the columns used in WHERE, JOIN ON, and ORDER BY for dominant query patterns
- Unused indexes are pure write tax — identify and drop them
- For partitioned tables: a local index is cheap to write, expensive to query across partitions; a global index is cheap to query, expensive to maintain consistently

**Write path vs. read path**:
- Every system has a write path (data arrives and is processed) and a read path (data is queried)
- An index shifts work from read to write: writes maintain the index; reads benefit from fast lookup. Materialized views, precomputed aggregates, and derived caches are the same trade-off at larger scale
- **The design question for any computation**: should it happen on the write path (precomputed, always current, higher write cost) or the read path (computed on demand, lower write overhead, higher read latency)?
- Systems that precompute on the write path can serve reads from any replica without coordination — the result is already there. Systems that compute on the read path require the read to hit a consistent view, which may require coordination
- A read-heavy system with slow queries is usually doing too much work on the read path. A write-heavy system with high write latency is usually doing too much work on the write path. Identify which path the bottleneck is on before optimizing
