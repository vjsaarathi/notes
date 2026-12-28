---
tags:
  - design-pattern
  - java
  - messaging
  - notification
---
# Notification

## The idea

Notification sends interested listeners an update when something happens. A notification may carry event data or simply signal that subscribers should refresh. It is commonly used for UI changes and in-process domain events.

## Java example

~~~~java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

record StockChanged(String sku, int quantity) {}

final class StockNotifications {
  private final List<Consumer<StockChanged>> listeners = new ArrayList<>();

  void subscribe(Consumer<StockChanged> listener) {
    listeners.add(listener);
  }

  void publish(StockChanged event) {
    for (Consumer<StockChanged> listener : List.copyOf(listeners)) {
      listener.accept(event);
    }
  }
}
~~~~

The publisher owns a list of listeners and sends the event to each. A real subscription API should return a handle that can unsubscribe and should define exception behavior.

## When it helps

Use notifications when UI components or modules need to react to state changes without being directly referenced by the producer.

## Benefits and trade-offs

- Publisher and listeners depend on an event contract, not one another.
- Multiple listeners can react to the same change.
- Unsubscription and thread safety require lifecycle rules.
- Synchronous delivery means one slow listener slows the publisher.
- Notification is usually transient; durable cross-service delivery needs a broker.

**Repository source:** [notification](https://github.com/iluwatar/java-design-patterns/tree/master/notification).
