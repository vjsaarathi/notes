---
tags:
  - ddia
  - partitioning
  - sharding
  - scalability
  - distributed-systems
source-chapter: 6
aliases:
  - 'Partitioning'
---
# Partitioning

Partitioning divides data so several nodes can store and process it. Each record needs a clear owner and requests need a reliable route. A poor key can make one machine the bottleneck.

```mermaid
flowchart LR
  Q[Query with partition key] --> R[Router]
  R -->|hash or range map| P1[Partition 1]
  R --> P2[Partition 2]
  R --> P3[Partition 3]
  P1 --> M[Merge results if query fans out]
  P2 --> M
  P3 --> M
```

Queries constrained by the ownership key can stay local. Queries without it may touch many partitions and pay routing, network, and merge costs.

## Range and hash
**Key-range partitioning** assigns contiguous intervals. It supports range scans, but sequential keys can overload the newest range. **Hash partitioning** spreads keys more evenly, but destroys natural order and makes range queries fan out.

Consistent hashing or virtual nodes can reduce movement when membership changes. They do not eliminate ownership tracking, rebalancing, or uneven request rates.

## Skew and hot keys
Even a balanced hash can encounter workload skew: one account or tenant may receive far more requests. Options include caching, splitting a hot entity into subkeys, replicating read-heavy data, or special routing. Each adds complexity and can affect ordering.

## Secondary indexes
A **local index** is partitioned with records. A non-partition-key query may visit every partition and merge results. A **global index** is partitioned by indexed value, enabling direct lookup but requiring distributed maintenance. The trade is read fan-out versus write coordination.

## Rebalancing and routing
Rebalancing moves data as nodes join, leave, or become uneven. Fixed partitions make transfers predictable; dynamic splitting adapts better but complicates metadata. Automatic movement needs limits, observability, and safe operator control.

Clients may use a router, coordinator, or cached metadata. Stale routing should yield a useful redirect or retry. Writes must be safe against duplicates.

## Example: event archive
Partitioning by date makes recent scans local but sends new writes to the newest partition. Hashing by tenant spreads writes but makes date queries touch many partitions. A time bucket plus hash can balance ingest and locality.

Cross-partition joins, sorts, and aggregates need data movement. Partial results can be computed locally and combined, but skew and global ordering remain costly.

## Checklist
Is the key used by common queries? Who are the hottest tenants? Can one entity exceed a partition's capacity? How much data moves on node changes? How do clients learn ownership changes? Which queries fan out?

## Connections
[[Replication]] can operate inside each partition. [[Storage and Retrieval]] explains local indexes. [[Transactions]] becomes harder across partitions. Related vault notes: [[Data Chunking and Distribution]], [[Metadata Management]].

For a practical key-selection checklist, see [[17 - Deep Dive - Choosing a Partition Key]].
