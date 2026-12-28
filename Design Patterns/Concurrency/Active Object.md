---
tags:
  - design-pattern
  - java
  - concurrency
  - active-object
---
# Active Object

## The idea

Active Object gives an object its own execution context. Callers submit requests to a queue and the object processes them on its own worker, separating method invocation from method execution.

This can serialize access to state without making every caller manage locks and threads.

## Java example

~~~~java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

final class PrintService implements AutoCloseable {
  private final ExecutorService worker = Executors.newSingleThreadExecutor();

  CompletableFuture<Integer> print(String text) {
    return CompletableFuture.supplyAsync(() -> {
      System.out.println("Printing: " + text);
      return text.length();
    }, worker);
  }

  public void close() {
    worker.shutdown();
  }
}

class Demo {
  public static void main(String[] args) {
    try (PrintService printer = new PrintService()) {
      CompletableFuture<Integer> job = printer.print("Hello");
      System.out.println("Caller can do other work");
      System.out.println("Characters printed: " + job.join());
    }
  }
}
~~~~

The single-thread executor is the object's private queue and worker. Calls are submitted in order, and the future carries the result or failure back to the caller.

## When it helps

Use Active Object for serialized background work, device access, or services that own mutable state and should process commands one at a time.

## Benefits and trade-offs

- Separates callers from thread scheduling.
- Serial execution can simplify shared-state safety.
- One slow operation blocks later work in the queue.
- Queue capacity, cancellation, failure reporting, and shutdown need explicit policies.
- Blocking on the future immediately removes the responsiveness benefit.

**Repository source:** [active-object](https://github.com/iluwatar/java-design-patterns/tree/master/active-object).
