---
tags:
  - design-pattern
  - java
  - messaging
  - publish-subscribe
---
# Publish-Subscribe

## The idea

Publish-Subscribe lets a publisher send an event to a topic without knowing the subscribers. A broker or event bus routes the event to all subscribers interested in that topic.

## Java example: simple in-process topic

~~~~java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

record Event(String topic, String payload) {}

final class EventBus {
  private final List<Consumer<Event>> subscribers = new ArrayList<>();

  void subscribe(Consumer<Event> subscriber) {
    subscribers.add(subscriber);
  }

  void publish(Event event) {
    for (Consumer<Event> subscriber : List.copyOf(subscribers)) {
      subscriber.accept(event);
    }
  }
}
~~~~

This small bus is synchronous and in-process. A message broker extends the idea across processes and can add durability, retries, and consumer groups.

## When it helps

Use publish-subscribe when one event should trigger several independent consumers or when producers and consumers should not know one another.

## Benefits and trade-offs

- Loosely couples senders and receivers in time and location when backed by a broker.
- New subscribers can be added independently.
- Delivery, ordering, retries, and duplicates need clear guarantees.
- Schema evolution affects every consumer.
- An in-memory event bus is not durable and can hide control flow.

Observer is commonly in-process and directly calls listeners; broker-based pub-sub can cross service boundaries and persist events.

**Repository source:** [publish-subscribe](https://github.com/iluwatar/java-design-patterns/tree/master/publish-subscribe).
