---
tags:
  - design-pattern
  - java
  - microservices
  - aggregator
---
# Microservices Aggregator

## The idea

An Aggregator calls several services, combines their results, and returns one response. It is also called API Composition. It can keep a client from making many calls and joining the data itself.

## Java example: composing flight and hotel results

~~~~java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.Executor;

record Flight(String code) {}
record Hotel(String name) {}
record TripSummary(Flight flight, Hotel hotel) {}

interface Flights { Flight search(String city); }
interface Hotels { Hotel search(String city); }

final class TripAggregator {
  private final Flights flights;
  private final Hotels hotels;
  private final Executor executor;

  TripAggregator(Flights flights, Hotels hotels, Executor executor) {
    this.flights = flights;
    this.hotels = hotels;
    this.executor = executor;
  }

  CompletableFuture<TripSummary> search(String city) {
    CompletableFuture<Flight> flight =
        CompletableFuture.supplyAsync(() -> flights.search(city), executor);
    CompletableFuture<Hotel> hotel =
        CompletableFuture.supplyAsync(() -> hotels.search(city), executor);
    return flight.thenCombine(hotel, TripSummary::new);
  }
}
~~~~

The calls are independent, so they run concurrently. The combined result arrives when both complete. A production aggregator should use timeouts and decide whether to return partial results if one service fails.

## When it helps

Use Aggregator for a dashboard or product page that needs data from several services, such as travel details from flights, hotels, and rental cars.

## Benefits and trade-offs

- Reduces client round trips and response-shaping code.
- Independent service calls can run in parallel.
- Total latency is still limited by the slowest required dependency.
- The aggregator adds a service to deploy and operate.
- It can become a bottleneck or absorb domain rules that belong elsewhere.
- Define partial-result, timeout, and fallback behavior explicitly.

**Repository source:** [microservices-aggregrator](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-aggregrator).
