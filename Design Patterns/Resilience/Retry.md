---
tags:
  - design-pattern
  - java
  - resilience
  - retry
---
# Retry

**Intent.** Repeat an operation after a failure that may be temporary. The policy should cap attempts and space them out, often with exponential backoff and jitter.

**Use it for:** transient network timeouts, rate limiting responses with retry guidance, or brief leader/resource contention.

**Benefits:** hides brief faults from callers and improves completion rates. **Pitfalls:** retries amplify load during an outage; retrying a non-idempotent operation can duplicate effects; retrying permanent errors wastes time.

## Java example: bounded backoff

~~~~java
import java.time.Duration;

class Retrier {
  static <T> T run(int maxAttempts, java.util.function.Supplier<T> operation) {
    RuntimeException last = null;
    for (int attempt = 1; attempt <= maxAttempts; attempt++) {
      try { return operation.get(); }
      catch (RuntimeException e) {
        last = e;
        if (attempt == maxAttempts) break;
        long baseMillis = 100L << (attempt - 1); // 100, 200, 400...
        long jitter = java.util.concurrent.ThreadLocalRandom.current()
            .nextLong(Math.max(1, baseMillis / 4));
        try { Thread.sleep(baseMillis + jitter); }
        catch (InterruptedException interrupted) {
          Thread.currentThread().interrupt();
          throw new IllegalStateException("retry interrupted", interrupted);
        }
      }
    }
    throw last;
  }
}
~~~~

Retry only errors known to be transient, respect an overall deadline, and keep a maximum delay. For writes, use an idempotency key or another deduplication mechanism. In real systems, avoid sleeping request/event-loop threads; use a scheduled asynchronous retry.

**Common mistakes:** infinite retries, retrying at every layer (multiplying attempts), ignoring Retry-After, and retrying a charge or order without deduplication.

**Repository example:** [retry](https://github.com/iluwatar/java-design-patterns/tree/master/retry).
