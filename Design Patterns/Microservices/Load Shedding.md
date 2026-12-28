---
tags:
  - design-pattern
  - java
  - microservices
  - load-shedding
---
# Load Shedding

## The idea

Load Shedding rejects some work early when a service is overloaded, so accepted work can still complete with reasonable latency. It is a form of admission control.

## Java example: limit in-flight operations

~~~~java
import java.util.concurrent.Semaphore;

final class ReportService {
  private final Semaphore capacity = new Semaphore(20);

  String generateReport() {
    if (!capacity.tryAcquire()) {
      throw new IllegalStateException("Service is busy; try again later");
    }
    try {
      return doExpensiveWork();
    } finally {
      capacity.release();
    }
  }

  private String doExpensiveWork() {
    return "report";
  }
}
~~~~

This limits concurrent operations, not requests per second. A web service could translate the rejection to an HTTP 503 or 429 response. Priority systems can reserve capacity for critical work.

## When it helps

Use load shedding at boundaries where incoming demand can exceed thread, memory, connection, or downstream capacity.

## Benefits and trade-offs

- Protects a service from cascading failure and resource exhaustion.
- Rejected work fails quickly instead of waiting in an enormous queue.
- Some users receive errors during overload.
- Retry behavior must be coordinated or clients may create a retry storm.
- Define which requests are rejected, and report overload clearly.

Load shedding differs from rate limiting: it reacts to capacity or load, while rate limiting enforces a configured request rate or quota.

**Repository source:** [microservices-load-shedding](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-load-shedding).
