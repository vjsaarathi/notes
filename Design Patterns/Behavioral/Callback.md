---
tags:
  - design-pattern
  - java
  - behavioral
  - callback
---
# Callback

## The idea

A callback is behavior passed to another piece of code so it can be called later, often when an operation completes or an event occurs.

## Java example

~~~~java
import java.util.function.Consumer;

final class SearchService {
  void search(String term, Consumer<String> onResult) {
    // A real service may run this later on a worker thread.
    String result = "Results for " + term;
    onResult.accept(result);
  }
}
class Demo {
  public static void main(String[] args) {
    SearchService service = new SearchService();
    service.search("design patterns",
        result -> System.out.println(result));
  }
}
~~~~

The caller chooses the response behavior by passing a lambda. In asynchronous code, document which thread invokes the callback and how errors are reported.

## When it helps

Use callbacks for event handlers, library extension points, and simple completion notifications.

## Benefits and trade-offs

- Lets a caller provide custom behavior without subclassing.
- Small callbacks are easy to express as lambdas.
- Nested callbacks can become difficult to follow.
- Thread assumptions and callback exceptions should be explicit.
- Prefer CompletableFuture or another composable abstraction when results have multiple stages, cancellation, or error recovery.

**Repository source:** [callback](https://github.com/iluwatar/java-design-patterns/tree/master/callback).
