---
tags:
  - design-pattern
  - java
  - messaging
  - polling-publisher
---
# Polling Publisher

## The idea

Polling Publisher regularly checks a source for new or changed records and publishes them to a broker or subscribers. It is useful when the source cannot emit events itself.

## Java example

~~~~java
record Change(long id, String value) {}
interface ChangeSource {
  java.util.List<Change> after(long lastSeenId);
}
interface Publisher {
  void publish(Change change);
}

final class PollingPublisher {
  private final ChangeSource source;
  private final Publisher publisher;
  private long cursor;

  PollingPublisher(ChangeSource source, Publisher publisher, long initialCursor) {
    this.source = source;
    this.publisher = publisher;
    this.cursor = initialCursor;
  }

  void pollOnce() {
    for (Change change : source.after(cursor)) {
      publisher.publish(change);
      cursor = Math.max(cursor, change.id());
    }
  }
}
~~~~

A scheduler would call pollOnce periodically. A production cursor must be stored durably and advanced with a safe delivery strategy so a crash does not lose events.

## When it helps

Use it to integrate legacy databases or APIs that expose changes only through queries.

## Benefits and trade-offs

- Works with sources that cannot publish events.
- Can be introduced without changing the source system.
- Updates are delayed by the polling interval.
- Frequent polling adds load even when nothing changed.
- A crash may cause duplicates or missed events; use durable cursors and idempotent consumers.

**Repository source:** [polling-publisher](https://github.com/iluwatar/java-design-patterns/tree/master/polling-publisher).
