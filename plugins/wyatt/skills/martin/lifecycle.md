# The Data Engineering Lifecycle

*(Reis & Housley, Fundamentals of Data Engineering)*

Every component of a data system lives somewhere in this lifecycle. Identify where before applying principles — the right concerns are stage-dependent.

```
Generate → Store → Ingest → Transform → Serve
                                           ↓
                              Analytics / ML / Reverse ETL
```

**Undercurrents** run beneath every stage — they are not optional add-ons:
- **Security**: encryption at rest and in transit, column-level access controls, PII handling, least-privilege service accounts
- **Data management**: schema ownership, master data, retention policies, data catalogs
- **DataOps**: CI/CD for pipelines, automated data quality tests, observability, alerting, SLA tracking
- **Orchestration**: DAG dependencies, retries with backoff, SLA enforcement, failure notifications
- **Software engineering**: version control, code review, testability, reproducibility

---

## Good Data Architecture Principles

**Prefer reversible decisions over irreversible ones.** Choosing a storage format you can migrate away from is better than one you can't. Avoid lock-in at every layer: formats (Parquet over proprietary), APIs (standard over vendor-specific), contracts (versioned over implicit). The cost of a wrong reversible decision is low; the cost of a wrong irreversible one compounds indefinitely.

**Build loosely coupled systems.** Components should communicate through stable, well-defined interfaces — schemas, contracts, APIs. Tight coupling (one system reading another's internal tables, two systems sharing a database) means a change in one breaks the other. The interface is the contract; the implementation can evolve independently.

**Choose common components over specialized ones.** A battle-tested tool with a large community is almost always better than a specialized tool that does one thing 10% better. Boring technology is a feature: known failure modes, available expertise, long-term support. Use innovation tokens sparingly — every non-standard component the team must maintain is a liability.

**Make decisions based on the team's actual capabilities.** An elegant architecture requiring skills the team doesn't have is worse than a simple architecture the team can own. The best architecture is one the team can build, operate, debug, and evolve without heroics.

**Architect for evolvability.** Business requirements change. Data sources change. Query patterns change. Prefer designs that allow new consumers, new sources, and new transformations to be added without modifying existing components.

---

## Stage Concerns

**Generate** (source systems: OLTP databases, event streams, SaaS APIs, IoT):
- What is the source system's consistency model? Can you read committed data or will you see partial transactions?
- What is the change model: full snapshot, CDC, append-only event log? CDC is preferable where available — it preserves history and reduces load on the source.
- Who owns the schema? Does the producer have any obligation to you when it changes? If not, you need a schema registry and forward-compatibility guarantees on your side.
- What is the realistic volume, velocity, and variety? Don't architect for 10× scale until the current system is stable.

**Store** (object storage, data warehouses, data lakes, lakehouses):
- Storage is cheap; retrieval costs are not. Partition and cluster for the dominant query pattern.
- Separate storage from compute where possible — enables independent scaling and cost control.
- Raw data should land immutably. Never overwrite the raw layer. Transformation errors can always be corrected by re-running; lost raw data cannot be recovered.
- Tiering: hot/warm/cold. Data not queried in 90 days should not cost the same as data queried hourly.

**Ingest** (batch extract, CDC, streaming, webhooks):
- Batch ingestion is simpler and more reliable than streaming for most use cases. Don't introduce streaming complexity until batch latency is provably insufficient.
- Every ingestion job needs an idempotency mechanism. Re-running a failed ingestion must not produce duplicates.
- Schema drift at ingestion is the most common silent failure. Detect it here — not downstream in a broken transformation hours later.

**Transform** (dbt, Spark, SQL, Python pipelines):
- Immutable inputs, deterministic logic, idempotent execution. The transformation layer should be entirely recomputable from stored raw data. If it can't be, you have a lineage gap.
- Test your transforms: row count assertions, not-null constraints, referential integrity, value range checks, distribution comparisons against prior runs. Data quality tests are not optional — they are the feedback loop that makes the pipeline trustworthy.
- Identify derived data dependencies clearly. A change upstream may invalidate multiple downstream transforms; document which and in what order they must be re-run.

**Serve** (dashboards, APIs, ML models, reverse ETL):
- Downstream consumers have implicit contracts. Make them explicit: schema, freshness SLA, quality definition, coverage expectation.
- **Data marts**: domain-specific subsets of the warehouse, optimized for one team's query patterns. A mart for the finance team has different grain, aggregation, and access control than one for marketing. Marts reduce query complexity and enforce domain boundaries — consumers query the mart, not the raw warehouse. Keep mart logic in version-controlled transformations (dbt), not ad hoc SQL.
- **Semantic layer / headless BI**: metrics defined as code, in one place, shared by all consumers. A single authoritative definition of "revenue" or "active user" that dashboards, APIs, and ML pipelines all derive from. Without a semantic layer, each consumer defines its own version of core metrics and they diverge. Tools: dbt metrics, Cube, LookML.
- **Reverse ETL**: data flowing from the warehouse back to operational systems (CRM, ad platforms, support tools) must respect the same contracts as any other consumer — including freshness, coverage, and correctness guarantees. Stale or incorrect data written back to operational systems can cause customer-facing harm.
- The serving layer is where correctness failures become business failures. Stale predictions, missing rows, and distribution shifts are invisible until a user or a model acts on them.

---

## Data Management

Data management is not a project — it is an ongoing operational discipline. It runs beneath every stage of the lifecycle.

**Data quality dimensions**: the vocabulary for describing what "good data" means. Every quality assertion should map to one or more of these:
- **Accuracy**: values reflect the real-world fact they represent
- **Completeness**: expected data is present; no required fields or entities are missing
- **Consistency**: the same fact has the same value across systems and pipeline stages
- **Timeliness**: data is available within the freshness SLA; stale data is a quality failure
- **Validity**: values conform to the defined domain (type, range, allowed values, format)
- **Uniqueness**: no unintended duplicates exist at the grain the consumer expects

A data quality failure is always a failure of one or more of these dimensions. Name the dimension when reporting or triaging a quality issue — it narrows the diagnosis.

**Metadata management**: metadata is as important as the data itself. Three types must be actively maintained:
- **Technical metadata**: schemas, data types, lineage (what produced this table, from what inputs, via what transformation), partitioning, and storage location. Lives in a schema registry or data catalog.
- **Operational metadata**: job run history, row counts per run, processing latency, SLA compliance history, cost per run. Lives in the orchestrator and observability layer.
- **Business metadata**: field definitions (what does `arr` mean in this context?), ownership (who is accountable for this dataset?), stewardship (who can answer questions about it?), and usage context. Lives in a data catalog and must be maintained by humans, not auto-generated.

**Data catalog**: the organizational interface to metadata. A catalog without business metadata is a schema browser — useful but not sufficient. A catalog without lineage cannot answer impact questions ("if this upstream table changes, what breaks?"). A catalog no one maintains is shelfware. Assign explicit owners to datasets; treat catalog entries as production artifacts.

**Governance**: governance is how you enforce data quality, access, and usage standards at scale without requiring a central team to approve every change.
- Define who can access what at column level (PII, financial data, customer data all have different access classes)
- Enforce retention policies programmatically — data that should be deleted in 90 days will not be deleted manually
- Audit trails for who accessed what and when are not optional in regulated industries
- Governance that relies on humans remembering rules will fail; governance enforced by tooling scales

---

## FinOps: Cost as an Architectural Constraint

Cost is a first-class architectural constraint, not an ops afterthought. Cloud data systems have no natural cost ceiling — instrument and optimize at every layer.

**Compute**: right-size clusters for the actual workload. Use spot/preemptible instances for batch jobs; reserve only what must be always-on. Don't run a 100-node cluster for a job that runs 20 minutes once a day.

**Storage**: separate storage from compute — enables independent scaling and cost control. Compress and partition to reduce scan volume. Apply tiering aggressively; data not queried in 90 days should not cost the same as data queried hourly.

**Query cost**: in column-oriented warehouses (BigQuery, Redshift, Snowflake), cost is proportional to bytes scanned. Partition pruning, column selection, and materialized views are cost controls, not just performance optimizations. A query that scans 10TB when 100GB would suffice is a correctness failure with a dollar sign.

**Egress**: data movement between cloud regions or providers carries egress fees that can dwarf storage costs at scale. Architect to minimize cross-region data movement.

**Pipeline cost**: know the cost per pipeline run. Instrument cost the same way you instrument latency. A pipeline that costs $10/run and runs 100×/day is $30K/month — that is an architectural decision, not an incidental one.

**FinOps invariant**: every pipeline and query should have an owner who knows its cost. Unowned cost is uncontrolled cost.

---

## Data Contracts

A data contract is an explicit agreement between a data producer and a data consumer specifying:
- **Schema**: fields, types, nullability, semantics (not just structure — what does the value mean?)
- **Freshness SLA**: maximum acceptable lag between source event and availability to the consumer
- **Quality definition**: acceptable null rates, value ranges, referential integrity constraints
- **Coverage**: expected row counts, entity coverage, completeness criteria

**Contracts are violated silently if not checked.** Every serving endpoint should have automated contract assertions that run post-load. A contract violation should halt downstream serving until resolved — not silently propagate bad data.

**Breaking contract changes require coordination**. Removing a field, changing a type, or reducing coverage are breaking changes. Notify downstream consumers, agree on a migration timeline, and version the contract.

---

## Orchestration as Architecture

Orchestration is not infrastructure — it is part of the architecture. An orchestration DAG encodes:
- **Dependency order**: what must complete before what
- **Retry policy**: how many attempts, with what backoff, on what failure classes
- **SLA enforcement**: what late completion triggers an alert
- **Failure routing**: does a failed task block all dependents, or can some proceed independently?

A pipeline with no orchestration has implicit orchestration — it's just undocumented and unenforceable. Make it explicit.

**Retry design**: retries must not re-execute non-idempotent steps. A retry that inserts a duplicate row, sends a duplicate notification, or overwrites a valid result is worse than no retry. Idempotency (see `pipelines.md`) is the prerequisite for safe retries.

**Alerting scope**: alert on SLA breach (output not available by expected time) and on quality assertion failure (output available but invalid). Operational alerting without quality alerting misses the most dangerous failure class.

---

## DataOps

DataOps is not a tool category — it is a discipline for making data pipelines reliable and evolvable.

**Automation first.** If you run a process manually more than once, automate it. Manual intervention in data pipelines is a reliability risk and a scaling failure. Runbooks are a stopgap; automation is the goal.

**Testing pyramid for data**:
- **Unit tests**: test individual transformation logic in isolation (a SQL model, a Python function). Fast, cheap, no infrastructure required.
- **Integration tests**: test that pipeline stages compose correctly — schema contracts are honored, row counts are within expected ranges, referential integrity holds across tables.
- **End-to-end quality tests**: validate that final output matches business expectations — coverage is complete, distributions are stable, known entities are present.

No layer substitutes for another. Unit tests catch logic errors; integration tests catch composition errors; end-to-end tests catch correctness failures that only appear in the full system.

**Incident response for data.** Data SLA breaches are incidents, not just tickets. Define explicitly: who is on-call for data quality, what triggers a page (pipeline failure *and* quality assertion failure), what the escalation path is, and what constitutes resolution — not "the job finished" but "the output is correct." Post-mortems should identify which invariant was violated and why the system didn't catch it sooner.

**Configuration as code.** All pipeline configuration — schedules, retry policies, alert thresholds, data contracts — lives in version control. Configuration that exists only in a UI is configuration that will drift, be lost, and cannot be reviewed or rolled back.

**Observability vs. monitoring.** Monitoring checks known failure conditions. Observability allows you to ask new questions about system behavior without deploying new instrumentation. Data systems need both: monitors for known invariants (null rate threshold, row count floor), and observability tooling (column-level profiling, lineage graphs) to investigate unknown anomalies.

---

## Data Mesh

Data mesh is an organizational architecture, not a technical one. It addresses a specific failure mode: the centralized data team becomes a bottleneck as the organization scales. Apply it when that bottleneck is the actual problem.

**Four principles (Zhamak Dehghani)**:
1. **Domain-oriented ownership**: data is owned and published by the domain that generates it. The team that owns the orders service publishes the orders data product. The central data team sets standards; domains own execution.
2. **Data as a product**: each domain treats its data outputs as products with explicit consumers, SLAs, schemas, and quality guarantees. "We expose a Kafka topic" is not a data product. "We publish a daily orders snapshot with a 4-hour freshness SLA, schema-versioned, with automated quality assertions" is.
3. **Self-serve data infrastructure**: domains can build and publish data products without waiting for a central team. Requires a platform team providing common tooling (storage, compute, quality frameworks, catalogs) that any domain can use without custom work.
4. **Federated computational governance**: standards (security, PII handling, quality minimums, contract format) are set centrally and enforced by tooling — not by requiring every change to route through a central team for approval.

**When data mesh applies**: multiple independent business domains each generating data other domains consume; a central data team that cannot keep pace with demand; domain teams with sufficient engineering maturity to own their data outputs.

**When it doesn't**: small organizations, teams without the capacity to own data products, or situations where the bottleneck is tooling or skill — not organizational structure. Data mesh adds organizational complexity; do not apply it to solve a tooling problem.
