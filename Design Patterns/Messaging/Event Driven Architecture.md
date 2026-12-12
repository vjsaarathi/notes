---
tags:
  - design-pattern
  - java
  - messaging
  - event-driven-architecture
---
# Event-Driven Architecture

## The idea

Event-Driven Architecture organizes communication around events: producers publish facts that happened, and consumers react. A single event can trigger several independent actions.

## Java example

~~~~java
record OrderPlaced(String orderId, int cents) {}
interface Events {
  void publish(Object event);
}
final class Checkout {
  private final Events events;
  Checkout(Events events) { this.events = events; }

  void place(String id, int cents) {
    // Validate and persist the order before announcing the fact.
    events.publish(new OrderPlaced(id, cents));
  }
}
final class ReceiptHandler {
  void on(OrderPlaced event) {
    System.out.println("Send receipt for " + event.orderId());
  }
}
final class InventoryHandler {
  void on(OrderPlaced event) {
    System.out.println("Reserve inventory for " + event.orderId());
  }
}
~~~~

Checkout reports an event and does not call each reaction directly. A framework or broker routes OrderPlaced to interested handlers.

## When it helps

Use event-driven communication when services or modules should react independently to business facts or when a producer should not know every consumer.

## Benefits and trade-offs

- Enables fan-out and loose coupling.
- Consumers can often scale independently.
- Ordering, duplicate delivery, and eventual consistency must be planned for.
- Failures are harder to trace because work crosses asynchronous boundaries.
- Use tracing, idempotent consumers, schema versioning, and a clear retry policy.

A direct command asks a known receiver to do something; an event announces something that has already happened.

**Repository source:** [event-driven-architecture](https://github.com/iluwatar/java-design-patterns/tree/master/event-driven-architecture).
