---
tags:
  - ddia
  - deep-dive
  - partitioning
  - sharding
  - distributed-systems
  - deep-dive-choosing-a-partition-key
aliases: [Choosing a Partition Key]
---
# Deep Dive: Choosing a Partition Key

The partition key determines data placement, request routing, and often the shape of distributed queries. Choosing it from the entity diagram alone is a mistake: workload frequency and skew matter just as much as data relationships.

## Evaluate a candidate key

Score each candidate against these questions:

1. **Distribution:** does it spread both bytes and request rate?
2. **Locality:** do common reads need only one partition?
3. **Growth:** can a single tenant or key become larger than one partition?
4. **Ordering:** do range scans matter, and does the key preserve useful order?
5. **Movement:** how much state must move when capacity changes?
6. **Uniqueness:** can IDs be created independently without coordination?
7. **Hot spots:** are new writes concentrated at one end or on a famous entity?

A good key balances the dominant read and write paths, not every possible query.

## Example: multi-tenant issue tracker

Partitioning by tenant keeps a tenant's projects and issues local. This makes tenant-scoped queries efficient and authorization boundaries clear. A very large tenant can become a hot shard. Partitioning by issue ID spreads load more evenly, but listing all issues for a tenant now requires a secondary index or fan-out.

A hybrid can assign ordinary tenants to one partition and split exceptional tenants into subpartitions. This makes routing more complex, so the exception path should be deliberate and observable.

## Range versus hash

Use range placement when ordered scans and locality matter, while planning for sequential-key hotspots. Use hashing when balanced distribution is more important than range locality. Composite schemes can use time buckets plus a hash suffix to avoid concentrating all new writes on one newest range.

## Secondary-index choices

A local index travels with the partitioned record. A query without the partition key can fan out to every shard. A global index routes by indexed term, but writes must update a separate distributed structure and may be eventually consistent. Decide which query deserves fast lookup and what staleness is acceptable.

## Rebalancing safely

Moving ownership is a protocol, not a file copy. The system must define who accepts writes during transfer, how concurrent updates are forwarded, when routing metadata changes, and how old owners reject stale clients. Versioned ownership or fencing prevents a former owner from continuing to mutate state.

Measure data moved, catch-up lag, request errors, and skew. A rebalancer that moves partitions faster than the system can repair them may make the cluster less stable.

## Connections

[[06 - Partitioning]] is the overview. [[03 - Storage and Retrieval]] covers local indexes. [[05 - Replication]] describes copies within a shard. The existing vault note [[Data Chunking and Distribution]] supplies a complementary storage perspective.
