---
tags:
  - ddia
  - deep-dive
  - replication
  - quorums
  - distributed-systems
  - deep-dive-replication-and-quorums
aliases: [Replication and Quorums]
---
# Deep Dive: Replication and Quorums

Replication has at least three separate dimensions: where writes are accepted, what acknowledgment means, and how divergent versions are reconciled. A topology name alone does not answer these questions.

## Acknowledgment is a durability promise

Suppose a leader has three copies. If it acknowledges after writing locally, low latency is possible, but a leader loss before propagation can lose the recent update. If it waits for a follower, the update survives some failures, but a slow or unreachable follower affects latency or availability. A policy should say which failure set it tolerates and what it means by durable.

Do not casually equate an in-memory acknowledgment with durable media. The implementation may acknowledge after a log append, a quorum, or a disk flush; these are distinct guarantees.

## Quorum overlap

For N replicas, a read quorum R and write quorum W overlap when R + W > N. This is useful intuition, but it relies on additional assumptions:

- Replica membership is stable and the read/write sets are counted consistently.
- The read can identify the newest version among responses.
- Concurrent writes are ordered or surfaced as conflicts.
- The system's fallback behavior does not silently choose a disjoint sloppy quorum.
- Acknowledged writes are not lost by a failure outside the assumed model.

Example: with N=3, W=2, R=2, any pair overlaps. Yet if two clients concurrently write different values, overlap does not tell the application which intent wins. Version metadata and a conflict policy are still needed.

## Sloppy quorum and hinted handoff

During a partition, a system may accept a write on a reachable node outside the key's normal replica set. This improves temporary availability. The substitute node stores a hint and later forwards the write to the intended replica. That is a weaker placement guarantee while the partition lasts; operators need to monitor repair completion and avoid treating every acknowledgment as equivalent.

## Conflict resolution is a data-model question

Last-writer-wins is simple but can erase a concurrent update and depends on a definition of “later.” Version vectors can identify that two changes are concurrent, but cannot decide their business meaning. A set can merge additions naturally; a bank balance generally cannot be merged by union.

Some applications preserve both versions and ask a user or domain rule to resolve them. This is often safer than silently inventing a winner.

## Read repair and anti-entropy

Read repair fixes stale replicas encountered by normal traffic. Anti-entropy compares replicas in the background, including keys that are rarely read. Both consume bandwidth and disk work. Recovery needs throttling: aggressive repair can overload a degraded system and extend the outage.

## Decision table

| Need | Common direction | Cost to examine |
|---|---|---|
| One clear write order | Single leader per shard | Leader bottleneck or failover |
| Local writes in several regions | Multi-leader | Conflict policy and causal ordering |
| High write availability without a central leader | Leaderless quorum | Version reconciliation and repair |
| Read your own writes | Session affinity or version token | Routing and wait behavior |
| Fast recovery after node return | Snapshot plus log catch-up | Resource pressure during repair |

## Connections

[[05 - Replication]] covers core strategies. [[08 - The Trouble with Distributed Systems]] explains uncertain failures. [[06 - Partitioning]] explains why the replica set is usually selected per partition. See the original [Dynamo paper](https://web.stanford.edu/class/cs244/papers/amazon-dynamo-sosp2007.pdf) for a concrete design.
