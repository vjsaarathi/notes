---
tags:
  - design-pattern
  - java
  - microservices
  - messaging
---
# Microservices Messaging

## The idea

Services exchange messages through a broker rather than making every interaction a synchronous call. Messages can represent a command to perform work or an event describing something that already happened.

## Java example

~~~~java
record OrderCreated(String orderId, int cents) {}
interface MessagePublisher {
  void publish(String topic, Object message);
}
final class OrderService {
  private final MessagePublisher publisher;
  OrderService(MessagePublisher publisher) { this.publisher = publisher; }

  void createOrder(String id, int cents) {
    // In a real service, persist the order and outbox record in one transaction.
    publisher.publish("orders.created", new OrderCreated(id, cents));
  }
}
final class InventoryConsumer {
  void on(OrderCreated event) {
    System.out.println("Reserve stock for " + event.orderId());
  }
}
~~~~

The publisher does not call the inventory consumer directly. The broker delivers the event independently. The comment matters: writing to a database and publishing separately can lose one side if the process crashes; a Transactional Outbox closes that gap.

## When it helps

Use messaging for asynchronous workflows, fan-out reactions, or when producers and consumers should be deployable independently.

## Benefits and trade-offs

- Decouples service availability and timing.
- Brokers can buffer bursts and deliver to several consumers.
- Adds eventual consistency, duplicate messages, and operational components.
- Consumers need idempotency and versioned message schemas.
- Use a direct synchronous call when the caller truly needs the immediate result.

**Repository source:** [microservices-messaging](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-messaging).
