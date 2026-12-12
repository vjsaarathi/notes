---
tags:
  - design-pattern
  - java
  - concurrency
  - promise
---
# Promise

A promise represents a value that may be completed later. Java's CompletableFuture is promise-like: one part of a program completes it and other parts attach transformations or callbacks.

Use it to compose asynchronous APIs and bridge callbacks into a result. Errors are represented too. Avoid blocking on a future from the only thread that can complete it.

~~~~java
import java.util.concurrent.CompletableFuture;

class Demo {
  public static void main(String[] args) {
    var result = new CompletableFuture<String>();

    result.thenApply(String::trim)
          .thenAccept(System.out::println)
          .exceptionally(error -> {
            error.printStackTrace();
            return null;
          });

    result.complete("  ready  ");
  }
}
~~~~

Callbacks may run on the thread completing the promise. Use an explicit executor for expensive work. Expose CompletionStage when consumers should observe but not complete your operation.

**Repository example:** [promise](https://github.com/iluwatar/java-design-patterns/tree/master/promise).
**Benefit:** Benefit: a future result can carry success or failure through a composable asynchronous pipeline.


## A value that will arrive later

A Promise represents a result that is not ready yet and will eventually complete with a value or failure. `CompletableFuture` can carry the result while work runs on an executor:

~~~~java
CompletableFuture<String> result = new CompletableFuture<>();
executor.execute(() -> {
  try { result.complete(loadText()); }
  catch (Exception ex) { result.completeExceptionally(ex); }
});
result.thenAccept(System.out::println);
~~~~

Prefer returning a future that the producer completes internally; exposing a mutable promise lets callers complete it unexpectedly. Define timeout, cancellation, and failure handling. Calling `join()` immediately blocks and removes the responsiveness benefit. A future is only a handle to eventual completion, not a thread or guarantee of success. Use `thenCompose` when the next step itself returns a future, avoiding nested futures.
