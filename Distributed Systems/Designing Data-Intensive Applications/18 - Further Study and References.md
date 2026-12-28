---
tags:
  - ddia
  - further-reading
  - references
  - study-material
  - distributed-systems
  - further-study-and-references
aliases: [DDIA Further Study]
---
# Further Study and References

A path from the conceptual notes to primary sources and practical verification. Read one paper or manual section at a time, then write down which guarantee it provides and what assumptions it makes.

## Primary sources

| Resource | Focus | Pair with |
|---|---|---|
| [Raft extended paper](https://web.stanford.edu/~ouster/cgi-bin/papers/raft-extended.pdf) | Leader election, replicated logs, safety, membership changes | [[09 - Consistency and Consensus]] |
| [Amazon Dynamo paper (SOSP 2007)](https://web.stanford.edu/class/cs244/papers/amazon-dynamo-sosp2007.pdf) | Availability, consistent hashing, versioning, quorum-style design | [[16 - Deep Dive - Replication and Quorums]] |
| [PostgreSQL concurrency control](https://www.postgresql.org/docs/current/mvcc.html) | MVCC and transaction isolation in one implemented database | [[15 - Deep Dive - Transaction Anomalies]] |
| [Apache Kafka design](https://kafka.apache.org/41/design/) | Partitioned logs, replication, processing guarantees | [[11 - Stream Processing]] |

## Suggested order

1. Revisit [[01 - Reliability, Scalability, Maintainability]] and write an SLO for a service you know.
2. Read the Dynamo paper after [[05 - Replication]]; mark each mechanism with the failure or workload it addresses.
3. Read the Raft paper after [[09 - Consistency and Consensus]]; separate election, replication, and safety.
4. Read the PostgreSQL concurrency section while working through [[15 - Deep Dive - Transaction Anomalies]].
5. Read Kafka's design section after [[11 - Stream Processing]] and identify which claims are broker-local versus end-to-end.
6. Complete two exercises in [[13 - Study Plan and Design Exercises]] and explain the recovery path aloud.

## Questions to ask of every source

- What is the system model: crash failures, partitions, timing assumptions?
- What is the unit of ordering or atomicity?
- What does an acknowledgment prove?
- Which state can be stale, and how is it repaired?
- Which guarantee is not provided?
- Which details are version-specific?

## Reference note

The supplied PDF is the first edition of Martin Kleppmann's *Designing Data-Intensive Applications* (2017). Product documentation changes over time; check the version deployed before translating a conceptual note into an operational decision.
