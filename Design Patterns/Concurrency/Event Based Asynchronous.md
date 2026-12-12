---
tags:
  - design-pattern
  - java
  - concurrency
  - event-based-asynchronous
---
# Event-Based Asynchronous

## The idea

Event-Based Asynchronous starts work and reports completion through an event or callback instead of making the caller wait for the result. The caller can continue while another thread performs the operation.

## Java example with CompletableFuture

~~~~java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

final class FileLoader implements AutoCloseable {
  private final ExecutorService io = Executors.newFixedThreadPool(2);

  CompletableFuture<String> load(String fileName) {
    return CompletableFuture.supplyAsync(() -> {
      // Replace this stand-in with file or network I/O.
      if (fileName.isBlank()) throw new IllegalArgumentException("file name required");
      return "Contents of " + fileName;
    }, io);
  }

  public void close() { io.shutdown(); }
}
~~~~

The result is delivered when the future completes. Callers can attach thenApply or thenAccept callbacks rather than blocking immediately.

## When it helps

Use it for slow I/O, background work, responsive applications, and independent operations that can overlap.

## Benefits and trade-offs

- Frees a caller thread while work is pending.
- Makes success or failure available as a completion value.
- Exceptions and cancellation occur asynchronously and need handling.
- Blocking on get immediately removes the responsiveness benefit.
- Use bounded executors and shut down resources owned by the service.

**Repository source:** [event-based-asynchronous](https://github.com/iluwatar/java-design-patterns/tree/master/event-based-asynchronous).
