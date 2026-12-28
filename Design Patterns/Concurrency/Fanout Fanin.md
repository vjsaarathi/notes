---
tags:
  - design-pattern
  - java
  - concurrency
  - fanout-fanin
---
# Fan-Out/Fan-In

Starts several independent tasks concurrently (fan-out), then combines their results (fan-in).

~~~~java
import java.util.concurrent.*;
class Dashboard {
  CompletableFuture<String> load(
      Executor executor,
      java.util.function.Supplier<String> inventory,
      java.util.function.Supplier<String> pricing) {
    var a=CompletableFuture.supplyAsync(inventory,executor);
    var b=CompletableFuture.supplyAsync(pricing,executor);
    return a.thenCombine(b,(stock,cost)->stock+" / "+cost);
  }
}
~~~~

Useful for dashboards or aggregation over independent services. Benefits: reduces total wait toward the slowest task rather than sum of times. Pitfalls: cancellation, partial results, deadlines, and resource limits; do not fan out unbounded work per request.

**Repository example:** [fanout-fanin](https://github.com/iluwatar/java-design-patterns/tree/master/fanout-fanin).

## Split work, then combine answers

Fan-out starts independent tasks in parallel; fan-in waits for and combines their results. A product page can load price and stock concurrently:

~~~~java
var price = CompletableFuture.supplyAsync(this::loadPrice, pool);
var stock = CompletableFuture.supplyAsync(this::loadStock, pool);
var page = price.thenCombine(stock, ProductPage::new);
~~~~

This can lower elapsed time when independent tasks are slow. It also consumes more concurrent capacity and forces a choice about partial failure: fail the whole response, return partial data, or use a fallback? Add deadlines and cancellation. Avoid blocking a small pool while waiting for work queued to that same pool. Fan-out is wasteful when tasks are tiny or depend on each other's outputs.
