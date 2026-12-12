---
tags:
  - design-pattern
  - java
  - distributed-systems
  - transactional-outbox
---
# Transactional Outbox

## The idea

Transactional Outbox stores a business change and the event that describes it in the same local database transaction. A separate publisher later sends the outbox event to a message broker.

This avoids a dangerous gap: the database commit can succeed while publishing fails, or publishing can happen before a database rollback.

## Java example

~~~~java
interface Transaction {
  void run(Runnable work);
}
interface Orders {
  void insert(String orderId);
}
interface Outbox {
  void add(String eventId, String payload);
}

final class PlaceOrder {
  private final Transaction transaction;
  private final Orders orders;
  private final Outbox outbox;

  PlaceOrder(Transaction transaction, Orders orders, Outbox outbox) {
    this.transaction = transaction;
    this.orders = orders;
    this.outbox = outbox;
  }

  void execute(String id) {
    transaction.run(() -> {
      orders.insert(id);
      outbox.add("order-created-" + id, "OrderCreated:" + id);
    });
  }
}
~~~~

The database transaction covers both writes. A publisher polls unpublished rows or reads a change-data-capture stream, sends each message, and marks it delivered. If it crashes after sending but before marking, it may send the same event again, so consumers still need idempotency.

## When it helps

Use Outbox when a service must publish an event reliably after committing its own database change without a distributed transaction.

## Benefits and trade-offs

- Business state and publication intent commit atomically.
- Avoids two-phase commit across database and broker.
- Requires a publisher process, retention/cleanup, and monitoring.
- Delivery is generally at least once; duplicates must be expected.
- Watch outbox age and failed rows so the queue does not silently stall.

**Repository source:** [transactional-outbox](https://github.com/iluwatar/java-design-patterns/tree/master/transactional-outbox).
