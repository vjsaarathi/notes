---
tags:
  - design-pattern
  - java
  - resilience
  - circuit-breaker
---
# Circuit Breaker

**Intent.** Stop calling a dependency that is repeatedly failing. The breaker moves from CLOSED (calls flow), to OPEN (calls fail fast), then HALF_OPEN (a limited probe checks recovery).

**Use it for:** remote services, databases, or other dependencies where repeated waits/failures waste threads and can cause cascading outages.

**Benefits:** fast failure preserves local capacity and gives a dependency time to recover. **Pitfalls:** thresholds and reset time need tuning; opening too eagerly causes avoidable errors; half-open probes need limits. A breaker does not retry failed work and does not fix the dependency.

## Java example: small stateful breaker

~~~~java
import java.time.*;
import java.util.concurrent.Callable;

final class CircuitBreaker {
  enum State { CLOSED, OPEN, HALF_OPEN }
  private State state = State.CLOSED;
  private int failures;
  private Instant retryAfter = Instant.MIN;
  private final int threshold;
  private final Duration coolDown;

  CircuitBreaker(int threshold, Duration coolDown) {
    this.threshold = threshold; this.coolDown = coolDown;
  }

  synchronized <T> T call(Callable<T> operation) throws Exception {
    if (state == State.OPEN) {
      if (Instant.now().isBefore(retryAfter)) throw new IllegalStateException("circuit open");
      state = State.HALF_OPEN;
    }
    try {
      T result = operation.call();
      failures = 0;
      state = State.CLOSED;
      return result;
    } catch (Exception e) {
      failures++;
      if (state == State.HALF_OPEN || failures >= threshold) {
        state = State.OPEN;
        retryAfter = Instant.now().plus(coolDown);
      }
      throw e;
    }
  }
}
~~~~

This teaching version serializes calls and allows one half-open probe. A production breaker usually records outcomes concurrently, distinguishes expected business errors from dependency failures, and reports metrics. Never count caller validation errors as remote failures.

**Use with:** timeouts, fallback behavior, and carefully bounded retries. Retrying while open defeats the purpose.

**Repository example:** [circuit-breaker](https://github.com/iluwatar/java-design-patterns/tree/master/circuit-breaker).
