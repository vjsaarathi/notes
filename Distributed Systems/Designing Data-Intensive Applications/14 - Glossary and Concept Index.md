---
tags:
  - ddia
  - glossary
  - reference
  - distributed-systems
  - glossary-and-concept-index
---
# Glossary and Concept Index

| Term | Working definition | See |
|---|---|---|
| ACID | Transaction concerns: atomicity, consistency, isolation, durability. | [[07 - Transactions]] |
| Anti-entropy | Background comparison and repair of replicas. | [[05 - Replication]] |
| At-least-once | Retry until acknowledgment; duplicates possible. | [[11 - Stream Processing]] |
| Backpressure | Slow upstream production when downstream capacity is limited. | [[11 - Stream Processing]] |
| Bloom filter | Probabilistic structure: definitely absent or possibly present. | [[03 - Storage and Retrieval]] |
| CDC | Change data capture: publish database changes downstream. | [[11 - Stream Processing]] |
| Causality | A relation in which one event could have influenced another. | [[09 - Consistency and Consensus]] |
| Consensus | Agreement on decisions under a stated fault model. | [[09 - Consistency and Consensus]] |
| Denormalization | Intentional duplication or precomputation for reads. | [[02 - Data Models and Query Languages]] |
| Event sourcing | Store domain events as history; derive current state by replay. | [[11 - Stream Processing]] |
| Fencing token | Increasing ownership token that lets a resource reject stale actors. | [[08 - The Trouble with Distributed Systems]] |
| Idempotency | Repeating an operation has the same effect as applying it once. | [[08 - The Trouble with Distributed Systems]] |
| Linearizability | Operations appear atomic in real-time order. | [[09 - Consistency and Consensus]] |
| LSM tree | Write-oriented structure using sorted files and background merging. | [[03 - Storage and Retrieval]] |
| MVCC | Keep versions so transactions can read consistent snapshots. | [[07 - Transactions]] |
| Partition | Dataset subset assigned to a node or group. | [[06 - Partitioning]] |
| Quorum | Required subset of replicas whose responses determine an operation. | [[05 - Replication]] |
| Replication lag | Delay before a write becomes visible on a replica. | [[05 - Replication]] |
| Serializable | Outcome equivalent to some serial transaction order. | [[07 - Transactions]] |
| Snapshot isolation | Stable transaction view; some cross-row anomalies remain. | [[07 - Transactions]] |
| Tail latency | Slow end of latency distribution, often p95 or p99. | [[01 - Reliability, Scalability, Maintainability]] |
| Watermark | Estimate that event-time data before a point is sufficiently complete for a policy. | [[11 - Stream Processing]] |
| Write amplification | Extra physical writes from indexing, compaction, replication, or updates. | [[03 - Storage and Retrieval]] |
| Write skew | Concurrent transactions alter different records yet jointly violate an invariant. | [[07 - Transactions]] |

## Topic index
- **Consistency:** [[05 - Replication]], [[07 - Transactions]], [[09 - Consistency and Consensus]]
- **Data movement:** [[06 - Partitioning]], [[10 - Batch Processing]], [[12 - Future of Data Systems]]
- **Failure handling:** [[01 - Reliability, Scalability, Maintainability]], [[05 - Replication]], [[08 - The Trouble with Distributed Systems]]
- **Schema change:** [[04 - Encoding and Evolution]], [[11 - Stream Processing]]
- **Storage internals:** [[03 - Storage and Retrieval]], [[06 - Partitioning]]
