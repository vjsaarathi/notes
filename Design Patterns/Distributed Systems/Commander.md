---
tags:
  - design-pattern
  - java
  - distributed-systems
  - commander
---
# Commander

## The idea

Commander packages a multi-step business request and coordinates the actions needed to complete it. In the repository's distributed-systems setting, it is used to centralize command coordination across components.

Think of it as the object that receives “book this trip” and coordinates flight and hotel operations, instead of making the client know every step.

## Java example

~~~~java
interface Reservation {
  String reserve();
  void cancel(String id);
}
final class TripCommander {
  private final Reservation flights;
  private final Reservation hotel;

  TripCommander(Reservation flights, Reservation hotel) {
    this.flights = flights;
    this.hotel = hotel;
  }

  boolean bookTrip() {
    String flightId = flights.reserve();
    try {
      hotel.reserve();
      return true;
    } catch (RuntimeException failure) {
      flights.cancel(flightId);
      return false;
    }
  }
}
~~~~

The caller invokes one operation. The commander owns the sequence and a simple compensation path.

## When it helps

Use a coordinator object when one command must trigger several operations and the client should not own their ordering.

## Benefits and trade-offs

- Puts workflow order in one place.
- Makes the complete use case easier to test.
- A synchronous in-memory commander is not durable across process crashes.
- Distributed work needs persisted progress, timeouts, retries, and idempotency.
- For a long-running cross-service workflow, model it explicitly as a Saga; do not mistake a command object for a distributed transaction.

**Repository source:** [commander](https://github.com/iluwatar/java-design-patterns/tree/master/commander).
