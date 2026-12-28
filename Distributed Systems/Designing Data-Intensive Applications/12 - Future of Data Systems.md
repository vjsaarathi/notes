---
tags:
  - ddia
  - data-integration
  - derived-data
  - correctness
  - distributed-systems
  - future-of-data-systems
source-chapter: 12
aliases:
  - 'Future of Data Systems'
---
# Future of Data Systems

Applications combine databases, search indexes, caches, warehouses, and stream processors. Each is good at a different job. The challenge is keeping derived copies trustworthy as data changes and components fail.

## Model the dataflow
Treat each store or view as a node in a graph. Edges represent transformations, replication, or ingestion. For every edge define schema, ordering, delivery, lag, and repair.

Write API -> system of record -> durable change log -> search index
                                            |-> warehouse
                                            |-> cache/read model

The system of record owns authoritative facts. Search results and caches are derived; they can be rebuilt only if transformation rules and enough history remain.

## Batch and stream complement each other
Batch recomputation is easier to reason about and can correct errors, but may be stale. Streaming updates quickly but has more complex state and recovery. Process changes incrementally and periodically compare or rebuild from source.

## Correctness is end to end
A write may commit in one system and fail in another. Use an outbox, idempotent consumers, versioned records, and reconciliation. Track whether the intended effect appears downstream, not only whether a message was delivered.

Enforce important invariants where authoritative state changes. A downstream service may see updates too late to enforce a global rule.

## Derived-view contract
Each materialized view needs a source of truth, transformation version, freshness objective, missing/duplicate detection, rebuild path, and owner.

## Trust and privacy
More copies mean more places to protect, audit, delete, and explain. Account for consent, retention, access boundaries, and consequences of joining datasets. “Might be useful later” is not sufficient reason to retain sensitive data.

## Example: product search
The product database owns price and inventory; a stream updates search. Search can show stale price, so checkout revalidates against the source. Reconciliation compares versions and repairs missing documents. Discovery and purchase enforcement have distinct roles.

## Questions
Which component owns each fact? Can derived stores be rebuilt? What freshness is promised? Where is each invariant enforced? How is divergence repaired? How do retention and deletion propagate?

## Connections
This ties together [[Storage and Retrieval]], [[Batch Processing]], [[Stream Processing]], [[Transactions]], and [[Encoding and Evolution]]. See also [[Common Strategies]] and [[Performance vs Reliability Tradeoffs]].
