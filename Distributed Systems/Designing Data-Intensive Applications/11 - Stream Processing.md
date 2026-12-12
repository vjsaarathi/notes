---
tags:
  - ddia
  - stream-processing
  - event-streams
  - messaging
  - distributed-systems
source-chapter: 11
aliases:
  - 'Stream Processing'
---
# Stream Processing

A stream is an unbounded sequence of events. A processor observes events, updates state, and emits results or views. It suits information that should stay current without waiting for a scheduled batch.

## Messaging and delivery
Queues usually distribute each item to one consumer in a group. Logs retain ordered records so consumers track offsets and replay. A partitioned log preserves order within each partition, not globally; partition key affects parallelism and ordering.

- **At most once:** may lose a message, avoids redelivery.
- **At least once:** retries until acknowledgment, so duplicates are possible.
- **Effectively once within a boundary:** deduplication, idempotency, or transactions make repeats indistinguishable from one effect.

Broker guarantees do not automatically make an email, payment, or arbitrary database update happen once. State the boundary.

## Event time and late data
Processing time is when software handles an event; event time is when it occurred according to its source. Offline devices and network delays create late arrivals. A watermark estimates completeness for a window; it is a policy, not proof no earlier event can arrive.

Define whether late data is dropped, updates prior results, or emits corrections. That affects storage and user expectations.

## State and recovery
Processors maintain state such as counts or joins. Recover it by replaying logs or restoring checkpoints. Input offsets and output state need a consistent relationship; otherwise restart may skip or repeat effects.

CDC exposes committed database changes downstream. Event sourcing stores domain events as authoritative history and derives state. Related but distinct: CDC mirrors mutations; event sourcing models domain facts as primary records.

Stream-stream joins need bounded time or retained state. Stream-table joins must decide whether to use the current table value or its value at event time.

## Example: delivery alerts
Package scans can arrive out of order after reconnect. Group by package and event time; detect missing scans after a deadline. A late scan may invalidate an alert, so model correction or resolution explicitly.

## Safeguards
Make handlers idempotent; define offset/state recovery; set retention for replay; monitor consumer lag, late-event rate, and state growth; specify duplicate and correction semantics.

## Further study
[Apache Kafka design](https://kafka.apache.org/41/design/) describes partitioned logs and the scope of transactional guarantees. Consult the deployed version for specifics.

## Connections
[[Encoding and Evolution]] matters because events outlive deployments. [[Batch Processing]] can recompute from history. [[Future of Data Systems]] combines both.
