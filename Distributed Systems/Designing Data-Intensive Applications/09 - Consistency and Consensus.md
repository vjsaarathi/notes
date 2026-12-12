---
tags:
  - ddia
  - consistency
  - linearizability
  - consensus
  - distributed-systems
  - consistency-and-consensus
source-chapter: 9
aliases:
  - 'Consistency and Consensus'
---
# Consistency and Consensus

“Consistency” is overloaded. Name the exact guarantee: who sees which writes, in what order, and under what failures. Consensus lets nodes agree on decisions; it does not make every operation instantaneous.

## Linearizability
A linearizable operation appears to take effect at one instant between invocation and response, respecting real-time order. If A completes before B starts, B must see A's effect. This is useful for coordination, locks, and unique-name allocation.

Linearizability may require a leader or quorum, costing latency or availability during partitions. It differs from serializability: linearizability concerns operations and real time; serializability concerns transactions equivalent to a serial execution.

## Causality and total order
Some events depend on others, such as a reply following a message. Causal order preserves dependencies while unrelated events proceed concurrently. A total order sequences every event and simplifies replicated state machines but requires coordination.

Wall-clock timestamps do not reliably create a total order. A replicated log with consensus establishes an agreed sequence for committed entries, generally waiting for a quorum.

## Consensus and state machines
Consensus is agreement under a stated fault model. A replicated state machine applies the same ordered commands to the same initial state; deterministic transitions produce matching replicas.

Raft separates leader election, log replication, and safety. A leader proposes entries; a quorum confirms commitment; followers apply committed entries in order. Majority quorums intersect, helping preserve committed decisions through leadership changes.

Consensus fits metadata, configuration, membership, and coordination. It is not necessarily right for every high-volume data write.

## Atomic commit is related, not identical
Two-phase commit asks participants to prepare, then directs commit or abort. A coordinator failure can block progress. Consensus can replicate coordinator state, but atomic commit and consensus solve different problems.

## Example: username reservation
Two regions receive requests for the same username. During a partition, independent decisions may both report success. Global uniqueness needs coordination or a rule assigning each name to one authority. The product chooses whether to wait or reject if that authority is unreachable.

## Further study
- [Raft extended paper](https://web.stanford.edu/~ouster/cgi-bin/papers/raft-extended.pdf): leader election, replication, safety.
- [Raft project site](https://raft.github.io/): papers and teaching visualizations.

## Connections
[[The Trouble with Distributed Systems]] explains why timeouts cannot establish truth. [[Replication]] covers lag and conflicts. [[Transactions]] covers isolation within a transaction boundary.
