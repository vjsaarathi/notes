---
tags:
  - design-pattern
  - java
  - concurrency
  - async-method-invocation
---
# Async Method Invocation

## The idea

Async Method Invocation starts work without waiting for it to finish, then returns a handle such as Future or CompletableFuture. The caller can keep working and inspect or compose the result later.

## Java example

~~~~java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

final class PriceService implements AutoCloseable {
  private final ExecutorService workers = Executors.newFixedThreadPool(4);

  CompletableFuture<Integer> priceCents(String sku) {
    return CompletableFuture.supplyAsync(() -> {
      if (sku.isBlank()) throw new IllegalArgumentException("SKU required");
      return 1200; // Stand-in for a remote lookup.
    }, workers);
  }

  CompletableFuture<String> quote(String sku) {
    return priceCents(sku).thenApply(
        cents -> sku + " costs " + cents + " cents");
  }

  public void close() {
    workers.shutdown();
  }
}
~~~~

The method returns a future immediately. thenApply transforms the result when it is available. If another asynchronous operation is returned from a step, use thenCompose to flatten the nested future.

## When it helps

Use asynchronous invocation for independent network calls, slow I/O, background jobs, and responsive user interfaces.

## Benefits and trade-offs

- Caller threads are not held while work is pending.
- Independent work can overlap.
- Errors and cancellation arrive later and must be handled.
- Calling join immediately makes the code synchronous again.
- Use bounded executors and explicit deadlines; do not create unlimited threads per request.

**Repository source:** [async-method-invocation](https://github.com/iluwatar/java-design-patterns/tree/master/async-method-invocation).
