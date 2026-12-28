---
tags:
  - ddia
  - exercises
  - study-plan
  - interview-prep
  - distributed-systems
  - study-plan-and-design-exercises
---
# Study Plan and Design Exercises

For each exercise, state assumptions, draw dataflow, name invariants, and describe a failure path. Start with promises, not product names.

## Four-week route
1. **Data and storage:** Read [[01 - Reliability, Scalability, Maintainability]] to [[04 - Encoding and Evolution]]. Model entities, list queries, sketch indexes, plan compatible schema change.
2. **Distributed placement:** Read [[05 - Replication]] and [[06 - Partitioning]]. Draw key ownership and reads; simulate node loss, hot key, and stale replica.
3. **Correctness:** Read [[07 - Transactions]] to [[09 - Consistency and Consensus]]. State “a seat is sold at most once”; identify the race and protection.
4. **Derived data:** Read [[10 - Batch Processing]] to [[12 - Future of Data Systems]]. Specify lag, retries, deduplication, corrections, and rebuild.

## Design prompts
### Photo sharing
Design upload, metadata, thumbnails, and feeds. Which data is authoritative? Which key partitions it? What if thumbnail generation is delayed? Which reads may be stale?

### Inventory reservation
Prevent overselling while supporting many reads. Define invariant, transaction boundary, timeout behavior, reservation expiry, and payment-failure recovery.

### Global activity feed
Compare fan-out-on-write and fan-out-on-read. Analyze popular publishers, users following many publishers, deletion, and ordering.

### Analytics pipeline
Ingest late and duplicate events. Define event identity, window policy, checkpointing, correction, and reconciliation.

### Configuration service
Clients need a consistent configuration version. Which operations need linearizability? What happens during a partition? How do old clients handle a new schema?

## Failure injection
What happens if caller times out after commit? A replica is missing during a write? A leader pauses and resumes? A consumer updates output but crashes before saving its offset? Routing metadata is stale during movement? An old reader sees a new field? An operator deletes wrong data?

## Self-assessment
Score 0 (absent), 1 (vague), or 2 (specific/testable): workload objectives; data ownership and invariants; partition/replica strategy; failure and recovery; consistency boundaries; operational repair; compatibility plan.

## Recall
- Why does R + W > N not always guarantee a latest read?
- How does write skew differ from a lost update?
- Why does timeout not prove non-execution?
- What does a partition key optimize, and what workload defeats it?
- How does a durable log differ from a work queue?
- What is the source of truth for each derived view in your project?
