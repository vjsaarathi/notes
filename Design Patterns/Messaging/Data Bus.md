---
tags:
  - design-pattern
  - java
  - messaging
  - data-bus
---
# Data Bus

## The idea

A Data Bus is a shared communication channel where components publish and consume data without direct references to every other component. It is useful in simulations and systems with many cooperating modules.

## Java example

~~~~java
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

record SensorReading(String sensor, int value) {}

final class ReadingBus {
  private final BlockingQueue<SensorReading> readings = new LinkedBlockingQueue<>();

  void publish(SensorReading reading) {
    readings.offer(reading);
  }

  SensorReading next() throws InterruptedException {
    return readings.take();
  }
}
~~~~

Producers submit readings and consumers take them. This example is in-memory and does not persist data or broadcast to multiple subscribers; a real data bus may be a broker with topic-based routing.

## When it helps

Use a bus when many components need to exchange events and direct point-to-point references would create a dense dependency network.

## Benefits and trade-offs

- Components can publish without knowing specific consumers.
- New producers and consumers can join through the shared contract.
- A central bus can become a bottleneck or untyped dumping ground.
- Define schemas, capacity, durability, ordering, and ownership.
- A queue gives one consumer each item; use pub-sub when every subscriber needs a copy.

**Repository source:** [data-bus](https://github.com/iluwatar/java-design-patterns/tree/master/data-bus).
