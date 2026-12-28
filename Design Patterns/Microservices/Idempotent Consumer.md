---
tags:
  - design-pattern
  - java
  - microservices
  - idempotent-consumer
---
# Idempotent Consumer

## The idea

An idempotent consumer can receive the same message more than once without repeating the business effect. Duplicate delivery is normal in many message systems, especially when a consumer crashes after doing the work but before acknowledging the message.

## Java example

~~~~java
record PaymentMessage(String messageId, String orderId, int cents) {}
interface PaymentStore {
  boolean alreadyApplied(String messageId);
  void charge(String orderId, int cents);
  void markApplied(String messageId);
}

final class PaymentConsumer {
  private final PaymentStore store;
  PaymentConsumer(PaymentStore store) { this.store = store; }

  void receive(PaymentMessage message) {
    if (store.alreadyApplied(message.messageId())) return;
    store.charge(message.orderId(), message.cents());
    store.markApplied(message.messageId());
  }
}
~~~~

This sketch demonstrates deduplication, but its three storage operations must be made atomic in a real implementation. A database transaction can insert the message ID with a unique constraint and update the payment record together. For an external payment provider, pass a stable idempotency key to the provider too.

## When it helps

Use it for payment, order, inventory, email, and other message consumers where redelivery must not repeat an effect.

## Benefits and trade-offs

- Allows safe broker redelivery after temporary failure.
- Makes consumers resilient to at-least-once delivery.
- Deduplication records need storage, retention, and cleanup.
- A check-then-act sequence can race unless protected by a transaction or uniqueness constraint.
- Message IDs must be stable across retries.

**Repository source:** [microservices-idempotent-consumer](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-idempotent-consumer).
