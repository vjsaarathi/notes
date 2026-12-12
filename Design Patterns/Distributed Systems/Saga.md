---
tags:
  - design-pattern
  - java
  - distributed-systems
  - saga
---
# Saga

## The idea

A Saga coordinates a business transaction across services by performing a sequence of local transactions. If a later step fails, earlier steps are addressed with **compensating actions**. A compensation is a new business action that tries to undo the effect; it is not a rollback of another service's database transaction.

## Java example: booking a trip

~~~~java
interface FlightBooking {
  String reserve();
  void cancel(String reservationId);
}
interface HotelBooking {
  String reserve();
  void cancel(String reservationId);
}

final class TripSaga {
  private final FlightBooking flights;
  private final HotelBooking hotels;

  TripSaga(FlightBooking flights, HotelBooking hotels) {
    this.flights = flights;
    this.hotels = hotels;
  }

  boolean book() {
    String flightId = flights.reserve();
    try {
      hotels.reserve();
      return true;
    } catch (RuntimeException hotelFailure) {
      flights.cancel(flightId); // Compensation for the completed step.
      return false;
    }
  }
}
~~~~

If the hotel reservation fails, the flight reservation is cancelled. A real saga also needs durable progress, timeouts, retries, and a plan for compensation failure.

## When it helps

Use a Saga when one workflow spans independently owned services or databases that cannot share one ACID transaction.

## Benefits and trade-offs

- Services retain local transactions and independent data ownership.
- Long-running workflows can recover step by step.
- Compensation may not perfectly reverse an action, such as a refund after a charge.
- Persist saga state so a process crash does not lose progress.
- Make each step and compensation idempotent and observable.

Orchestration uses a coordinator to direct steps. Choreography has services react to one another's events. Choose based on workflow complexity and operational clarity.

**Repository source:** [saga](https://github.com/iluwatar/java-design-patterns/tree/master/saga).
