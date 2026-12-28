---
tags:
  - ddia
  - storage-engines
  - indexes
  - analytics
  - distributed-systems
  - storage-and-retrieval
source-chapter: 3
aliases:
  - 'Storage and Retrieval'
---
# Storage and Retrieval

Storage engines trade among fast writes, point lookups, range scans, and analytical reads. Knowing the structures explains why databases combine approaches.

## Logs, indexes, compaction
An append-only log makes writes sequential, but scanning all history for one key gets slower. An index maps keys to locations, improving reads while adding storage and write work.

Log-structured engines append new versions and later discard obsolete ones through compaction. LSM trees use in-memory tables and immutable sorted files; merging supports lookup and scans. Bloom filters can rule out files that definitely lack a key.

Compaction consumes disk bandwidth, CPU, and temporary space. It competes with foreground traffic and affects tail latency. Plan for this background work.

## B-trees and pages
B-trees keep keys ordered in pages and update paths through a balanced tree. Reads follow a small number of references, and range scans are natural. Updates may rewrite pages and need careful crash recovery.

LSM designs often favor write throughput and sequential I/O; B-trees often favor stable reads and in-place lookup. Results depend on workload, hardware, cache, and implementation. Benchmark the actual access pattern.

## Indexes are maintained views
Every secondary index accelerates selected queries and adds write work. A composite index is ordered by leading columns; it may serve prefix queries but not every permutation. Covering indexes avoid fetching base rows at the cost of storage.

An index is derived data and can need rebuilding. Too many indexes make writes and migrations costly.

## Transactions versus analytics
Transactional workloads issue many small reads and writes, often by key. Analytics scans ranges and aggregates. Row layouts suit whole-record access; column layouts read requested fields and compress repeated values. Warehouses often use fact tables for measurements and dimensions for context.

## Example: order service
A customer page needs recent orders, so an index on customer and creation time is useful. A finance report scans amounts by month and region; a columnar warehouse fits that scan. One layout rarely optimizes both equally.

## Operations
Measure write/read amplification, compaction or vacuum behavior, cold-cache performance, index size, full-disk behavior, and restore duration. Include concurrent load, not only isolated query speed.

## Connections
[[Partitioning]] spreads storage and query work across nodes. [[Replication]] copies logs or pages. [[Batch Processing]] scans files; [[Stream Processing]] incrementally maintains views.
