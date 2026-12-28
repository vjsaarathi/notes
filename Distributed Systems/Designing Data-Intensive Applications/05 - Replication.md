---
tags:
  - ddia
  - replication
  - consistency
  - availability
  - distributed-systems
source-chapter: 5
aliases:
  - 'Replication'
---
# Replication

Replication keeps data on multiple nodes. It can improve read capacity, reduce geographic latency, and preserve service through node loss. The hard question is how copies converge when writes, delays, and failures overlap.

```mermaid
sequenceDiagram
  participant C as Client
  participant L as Leader
  participant F1 as Follower A
  participant F2 as Follower B
  C->>L: write(key, value)
  L->>L: append to local log
  L-->>F1: replicate log entry
  L-->>F2: replicate log entry
  L-->>C: acknowledge by configured policy
```

The acknowledgment policy determines when success is reported; the diagram does not imply every follower must respond. That choice controls the durability and latency tradeoff.

## Single leader
One node accepts writes and propagates a log to followers. A clear write order simplifies conflicts. Followers can serve reads but may be stale. Synchronous replication waits for selected followers before acknowledging; asynchronous replication responds sooner but risks losing recent acknowledged work if the leader fails before propagation.

Replica lag is visible behavior. Useful session guarantees include **read your writes** (see one's completed update), **monotonic reads** (do not move backward), and **consistent prefix** (observe causally related updates in order). Session routing or version tokens can help, with latency and availability costs.

## Multiple leaders
Multiple leaders accept writes, often across regions or offline sites. Concurrent edits are possible, so conflict policy is a product decision: reject one, merge fields, choose a deterministic winner, or preserve both for resolution. Last-writer-wins can silently discard intent and depends on clocks.

## Leaderless and quorum
Let N be replica count, W required write acknowledgments, and R replicas consulted for a read. R + W > N makes read and write sets overlap, but does not guarantee the newest value under concurrent writes, sloppy quorums, or partitions.

Read repair and anti-entropy compare replicas and repair divergence. Version vectors can detect concurrency without pretending physical clocks provide a perfect order. Application logic still decides how values combine.

## Recovery is part of design
New followers need a consistent snapshot plus changes made while copying. Returning nodes must catch up safely. Repair traffic competes with normal workload; recovery can worsen overload. Bound and observe it.

## Example: offline cart
Two devices add items while disconnected. A set of item IDs with per-item quantities can merge independent additions. If both devices overwrite one total, last-write-wins may lose intent. The data model determines whether automatic conflict resolution is possible.

## Questions
Which nodes accept writes? What does acknowledgment guarantee? Which reads may be stale and how long? What happens to concurrent edits? How does a failed replica rejoin?

## Connections
[[Partitioning]] divides ownership; replication copies it. [[Transactions]] groups changes. [[Consistency and Consensus]] explains stronger ordering. See also [[Fault Tolerance and Replication]].

For quorum assumptions and conflict handling, see [[16 - Deep Dive - Replication and Quorums]].
