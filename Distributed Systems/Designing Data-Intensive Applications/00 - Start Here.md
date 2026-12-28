---
title: Designing Data-Intensive Applications - Start Here
tags:
  - distributed-systems
  - databases
  - study-guide
  - ddia
  - start-here
source: Martin Kleppmann, Designing Data-Intensive Applications, 1st ed. (2017)
---
# Designing Data-Intensive Applications: Start Here

This linked study guide explores ideas that recur when software must store important data, serve it quickly, survive failures, and change safely. The durable skill is asking what a system promises, where its state lives, and what happens when timing or hardware behaves unexpectedly.

> [!abstract] Central design question
> How can an application keep data correct and useful as load, failure, and change become normal conditions?

## Reading map
| Path | Notes | Purpose |
|---|---|---|
| Foundations | [[01 - Reliability, Scalability, Maintainability]] to [[04 - Encoding and Evolution]] | Define system qualities, choose models, understand storage, evolve formats. |
| Distributed data | [[05 - Replication]] to [[09 - Consistency and Consensus]] | Place copies and partitions; handle transactions, partial failure, and agreement. |
| Derived data | [[10 - Batch Processing]] to [[12 - Future of Data Systems]] | Build computation pipelines from logs and events. |
| Practice | [[13 - Study Plan and Design Exercises]] and [[14 - Glossary and Concept Index]] | Test understanding and navigate concepts. |
| Deep dives | [[15 - Deep Dive - Transaction Anomalies]], [[16 - Deep Dive - Replication and Quorums]], [[17 - Deep Dive - Choosing a Partition Key]] | Work through subtle cases and tradeoffs. |
| References | [[18 - Further Study and References]] | Continue with papers and current technical documentation. |

## Mental model
Application needs -> data model -> storage engine -> partition and/or replicate -> coordination and transactions -> derived views -> operations

```mermaid
flowchart TD
  A[Application needs] --> B[Data model]
  B --> C[Storage engine]
  C --> D{Distributed?}
  D -->|Scale| E[Partition]
  D -->|Copies| F[Replication]
  E --> G[Coordination and transactions]
  F --> G
  G --> H[Derived views]
  H --> I[Operations and evolution]
```

Each arrow adds a contract. A schema defines interpretation; an index defines how data is found; replication defines which copies may lag; a transaction defines which changes appear together; a stream processor defines how views catch up. Bugs often form where contracts meet.

## Three system qualities
- **Reliability:** correct behavior despite component faults and human mistakes. Availability is one part of reliability.
- **Scalability:** handling a changed workload by adding resources or changing system shape. A benchmark without a workload model says little.
- **Maintainability:** people can operate, understand, and safely change the system. Simplicity reduces accidental complexity, not domain complexity.

## How to use these notes
1. Follow links from a chapter note into connected concepts.
2. Draw the request path and mark what each component stores and promises.
3. Work an exercise in [[13 - Study Plan and Design Exercises]] from memory.
4. Check current product documentation before relying on implementation details.

## Source and scope
Original explanations based on themes in Martin Kleppmann's *Designing Data-Intensive Applications* (O'Reilly, 2017, first edition), with independent examples and exercises. This is a study guide, not a reproduction of the book's chapters; the original remains valuable for its extended arguments, history, and case studies.

## Further study
- [Raft extended paper](https://web.stanford.edu/~ouster/cgi-bin/papers/raft-extended.pdf) for replicated state machines and consensus.
- [PostgreSQL concurrency control](https://www.postgresql.org/docs/current/mvcc.html) for a concrete MVCC implementation.
- [Apache Kafka design](https://kafka.apache.org/41/design/) for a modern log-based stream system.
- [Dynamo paper (2007)](https://web.stanford.edu/class/cs244/papers/amazon-dynamo-sosp2007.pdf) for a highly available key-value design.

## Nearby vault notes
[[Distributed Systems & HDFS - Complete Study Notes]] · [[Fault Tolerance and Replication]] · [[Metadata Management]] · [[Performance vs Reliability Tradeoffs]]
