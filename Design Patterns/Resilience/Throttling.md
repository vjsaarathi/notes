---
tags:
  - design-pattern
  - java
  - resilience
  - throttling
---
# Throttling (Rate Limiting)

**Intent.** Limit how quickly a client or system may perform an operation. A rate limiter protects capacity and enforces a fair-use contract.

**Use it for:** public APIs, expensive endpoints, login attempts, and downstream services with fixed capacity.

**Benefits:** predictable load and protection from accidental spikes. **Pitfalls:** limits must account for burstiness and distributed instances; a per-process limiter is not a global quota. Decide whether excess requests wait or receive a rejection.

## Java example: simple token bucket

The bucket refills at a steady rate up to a maximum burst size. This in-memory example is process-local.

~~~~java
import java.time.*;

final class TokenBucket {
  private final double capacity;
  private final double tokensPerSecond;
  private double tokens;
  private Instant updated = Instant.now();

  TokenBucket(double capacity, double tokensPerSecond) {
    this.capacity = capacity;
    this.tokensPerSecond = tokensPerSecond;
    this.tokens = capacity;
  }

  synchronized boolean tryAcquire() {
    Instant now = Instant.now();
    double elapsed = Duration.between(updated, now).toNanos() / 1_000_000_000.0;
    tokens = Math.min(capacity, tokens + elapsed * tokensPerSecond);
    updated = now;
    if (tokens < 1) return false;
    tokens -= 1;
    return true;
  }
}
~~~~

A server can return HTTP 429 when tryAcquire is false and include a retry hint. For multiple application instances, coordinate state in a shared store or use a gateway. Also protect the limiter itself from unbounded per-user key growth.

**Repository example:** [throttling](https://github.com/iluwatar/java-design-patterns/tree/master/throttling).
