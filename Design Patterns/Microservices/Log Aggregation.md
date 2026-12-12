---
tags:
  - design-pattern
  - java
  - microservices
  - log-aggregation
---
# Log Aggregation

## The idea

Log Aggregation collects logs from multiple service instances into a central system for search and analysis. Instead of logging into each machine, operators can query events across the application.

## Java example: structured log event boundary

~~~~java
record LogEvent(String service, String traceId, String level, String message) {}
interface LogSink {
  void publish(LogEvent event);
}
final class OrderService {
  private final LogSink logs;
  OrderService(LogSink logs) { this.logs = logs; }

  void accepted(String traceId, String orderId) {
    logs.publish(new LogEvent(
        "orders", traceId, "INFO", "accepted order " + orderId));
  }
}
~~~~

The record makes service name, trace ID, severity, and message separate fields. A real app would usually write through a logging facade to a collector rather than synchronously call a remote log server.

## When it helps

Use centralized logs for production debugging, audit trails, and operational search across many instances.

## Benefits and trade-offs

- Search and correlate logs from different services in one place.
- Structured fields support filtering and dashboards.
- Storage, indexing, and retention have cost.
- Logs are not metrics or traces; each answers different questions.
- Never log secrets; restrict access to sensitive records.

**Repository source:** [microservices-log-aggregation](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-log-aggregation).
