---
tags:
  - ddia
  - batch-processing
  - mapreduce
  - data-pipelines
  - distributed-systems
source-chapter: 10
aliases:
  - 'Batch Processing'
---
# Batch Processing

Batch processing reads bounded input, computes a result, and writes output. It fits historical scans, reproducible transformations, and jobs that need not answer an interactive request.

## Distributed execution
Unix pipelines connect small programs through streams. Distributed systems extend this across machines, adding partitioning, shuffle, retries, and durable intermediate output.

MapReduce splits records among workers, maps them to key-value pairs, groups by key, then reduces each group. The shuffle moves records so equal keys meet. This is parallelizable for suitable tasks, but data movement and skew can dominate.

## Joins and materialization
A reduce-side join partitions both datasets by join key and combines groups; it is flexible but moves data. A map-side join avoids shuffle when inputs are compatibly partitioned or one side is small enough to distribute.

Durable intermediate results aid restart and inspection but cost storage and time. Pure functions, immutable inputs, and versioned outputs improve reproducibility. Write a fresh result and promote it only after validation.

Graph algorithms may require repeated message rounds. Keeping state in memory can reduce disk shuffles, at the cost of specialized execution and operations.

## Example: monthly revenue
Read immutable order events; emit month, currency, amount; sum by key; compare row counts and totals with source partitions; write a versioned result; update a pointer only after success.

## Checklist
Is input bounded and repeatable? How large is shuffle? Are keys skewed? Are checkpoints useful? Can retries safely version output? How is quality checked?

## Connections
Batch jobs build views over [[Storage and Retrieval]]. [[Stream Processing]] handles ongoing input; [[Future of Data Systems]] combines recomputation with incremental updates.
