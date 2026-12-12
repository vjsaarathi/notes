---
tags:
  - design-pattern
  - java
  - data-access
  - write-ahead-log
---
# Write-Ahead Log

Records a change durably before applying it to the main data structure. After a crash, the log can be replayed to recover acknowledged updates.

~~~~java
interface DurableLog {
  void appendAndSync(String record);
}
final class TinyStore {
  private final DurableLog log;
  private final java.util.Map<String,String> data=new java.util.HashMap<>();
  TinyStore(DurableLog l){log=l;}
  synchronized void put(String key,String value) {
    log.appendAndSync("PUT "+key+" "+value); // durable first
    data.put(key,value);
  }
}
~~~~

Useful in databases and durable queues. Benefits: recovery after partial failure. Pitfalls: log record format, torn writes, replay idempotence, checksums, compaction, and fsync costs require careful engineering. Use a proven storage engine rather than inventing a WAL casually.

**Repository example:** [write-ahead-log](https://github.com/iluwatar/java-design-patterns/tree/master/write-ahead-log).

## Log a change before applying it

A Write Ahead Log appends intended changes durably before updating the main data structure. After a crash, the system replays committed log records to recover work. The ordering matters: acknowledge a write only after the log is durable to the level promised to callers.

A storage engine may append an operation ID and payload, flush, apply the change, then checkpoint progress. Production logs need checksums, versioned record formats, torn-write recovery, idempotent replay, and compaction rules. WAL is appropriate for databases and durable queues; ordinary application code should use its database's transaction log instead of inventing one. A log is not a complete backup: it requires a valid base snapshot and careful retention.
