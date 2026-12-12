---
tags:
  - design-pattern
  - java
  - messaging
  - event-aggregator
---
# Event Aggregator

## The idea

Event Aggregator provides one point to subscribe to events from multiple publishers and routes those events to interested handlers. It reduces the number of direct subscriptions a component must manage.

## Java example

~~~~java
import java.util.*;
import java.util.function.Consumer;

record UserSignedUp(String email) {}
record PaymentFailed(String orderId) {}

final class EventAggregator {
  private final Map<Class<?>, List<Consumer<Object>>> handlers = new HashMap<>();

  <T> void on(Class<T> type, Consumer<T> handler) {
    handlers.computeIfAbsent(type, key -> new ArrayList<>())
        .add(event -> handler.accept(type.cast(event)));
  }

  void publish(Object event) {
    for (Consumer<Object> handler :
        handlers.getOrDefault(event.getClass(), List.of())) {
      handler.accept(event);
    }
  }
}
~~~~

The aggregator routes by event class. A production version should support unsubscription, thread safety, exception isolation, and possibly asynchronous delivery.

## When it helps

Use an Event Aggregator in a UI or modular application where many sources publish events and listeners need one subscription boundary.

## Benefits and trade-offs

- Centralizes subscription and routing logic.
- Publishers need not know their listeners.
- Debugging can be harder because event flow is indirect.
- A single aggregator can become a global dependency or bottleneck.
- Keep event types explicit and define listener lifecycle.

**Repository source:** [event-aggregator](https://github.com/iluwatar/java-design-patterns/tree/master/event-aggregator).
