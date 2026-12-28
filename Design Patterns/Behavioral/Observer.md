---
tags:
  - design-pattern
  - java
  - behavioral
  - observer
---
# Observer

## The idea

Observer creates a one-to-many relationship between a subject and its listeners. When the subject changes or publishes an event, it notifies interested observers. The publisher knows the listener interface, not each listener's concrete class.

A weather display is a simple example: the station publishes a new reading and several displays react.

## Java example: temperature subscribers

~~~~java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

final class WeatherStation {
  private final List<Consumer<Integer>> listeners = new ArrayList<>();

  void subscribe(Consumer<Integer> listener) {
    listeners.add(listener);
  }

  void unsubscribe(Consumer<Integer> listener) {
    listeners.remove(listener);
  }

  void setTemperature(int celsius) {
    for (Consumer<Integer> listener : List.copyOf(listeners)) {
      listener.accept(celsius);
    }
  }
}

class Demo {
  public static void main(String[] args) {
    WeatherStation station = new WeatherStation();
    Consumer<Integer> phone = value -> System.out.println("Phone: " + value);
    Consumer<Integer> display = value -> System.out.println("Display: " + value);

    station.subscribe(phone);
    station.subscribe(display);
    station.setTemperature(21);
    station.unsubscribe(phone);
    station.setTemperature(22);
  }
}
~~~~

The publisher iterates over a copy so a listener can subscribe or unsubscribe while an event is being delivered without changing the active iteration.

## When it helps

Use Observer for UI updates, in-process domain notifications, plugin callbacks, and systems where one change should notify several independent listeners.

## Benefits and trade-offs

- Publishers do not need to know concrete subscriber types.
- New listeners can be added without changing the publisher.
- A forgotten subscription can retain objects and cause memory leaks.
- Synchronous listeners can slow down the publisher; one listener exception may prevent later listeners from running.
- Decide whether ordering, thread safety, asynchronous delivery, and event replay matter.

Observer is usually in-process and immediate. Publish-subscribe often uses a broker so senders and receivers can be in different processes and delivery can be durable.

**Repository source:** [observer](https://github.com/iluwatar/java-design-patterns/tree/master/observer).
