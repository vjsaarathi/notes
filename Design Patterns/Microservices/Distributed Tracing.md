---
tags:
  - design-pattern
  - java
  - microservices
  - distributed-tracing
---
# Distributed Tracing

## The idea

Distributed Tracing follows one request as it moves through several services. A trace identifier is propagated so logs and timing spans from different services can be connected.

## Java example: explicit context propagation

~~~~java
record TraceContext(String traceId) {}

interface InventoryClient {
  void reserve(String orderId, TraceContext trace);
}

final class OrderService {
  private final InventoryClient inventory;
  OrderService(InventoryClient inventory) { this.inventory = inventory; }

  void place(String orderId, TraceContext trace) {
    log(trace, "order accepted");
    inventory.reserve(orderId, trace); // Forward the same trace context.
  }

  private void log(TraceContext trace, String message) {
    System.out.println(trace.traceId() + " " + message);
  }
}
~~~~

Passing the context explicitly makes propagation visible. Production Java systems commonly use OpenTelemetry context propagation to carry trace context across HTTP, messaging, and asynchronous boundaries.

## When it helps

Use tracing to troubleshoot latency and failures that cross service boundaries.

## Benefits and trade-offs

- Lets operators follow one request end to end.
- Helps identify which service or dependency adds latency.
- Collecting and retaining traces costs storage and processing.
- Sampling may omit individual requests; sensitive data should not be placed in baggage.
- Correlation IDs in logs are useful but are not a substitute for span timing.

**Repository source:** [microservices-distributed-tracing](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-distributed-tracing).
