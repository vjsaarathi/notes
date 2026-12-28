---
tags:
  - design-pattern
  - java
  - concurrency
  - actor-model
---
# Actor Model

**Intent.** Concurrent components own their state and communicate through messages. An actor processes one message at a time, so peers do not directly mutate its fields.

**Use it for:** many independent stateful workers, event processing, or distributed systems designed around message passing.

**Benefits:** isolation reduces shared-memory races; messages make component protocols visible and can be routed independently.

**Pitfalls:** asynchronous delivery makes ordering, failure, and acknowledgement important. Mailboxes need capacity policies. Do not assume that sending a message means it was processed. Avoid mutable messages shared with the sender.

## Java example: a tiny mailbox actor

This example demonstrates the core idea, not a full actor runtime with supervision and routing.

~~~~java
import java.util.concurrent.*;

final class CounterActor implements AutoCloseable {
  private final ExecutorService mailbox = Executors.newSingleThreadExecutor();
  private int count; // Only mailbox tasks access this field.

  CompletableFuture<Integer> increment() {
    return CompletableFuture.supplyAsync(() -> ++count, mailbox);
  }

  CompletableFuture<Integer> value() {
    return CompletableFuture.supplyAsync(() -> count, mailbox);
  }

  public void close() { mailbox.shutdown(); }
}

class Demo {
  public static void main(String[] args) {
    try (var counter = new CounterActor()) {
      var one = counter.increment();
      var two = counter.increment();
      System.out.println(two.join()); // 2; mailbox preserves submission order
    }
  }
}
~~~~

The executor serializes messages, so no lock is needed around count. An actor library becomes useful when you need supervision, restart policies, routing, bounded mailboxes, or remote actors.

**Repository example:** [actor-model](https://github.com/iluwatar/java-design-patterns/tree/master/actor-model).

## Reading the example

`increment()` does not change `count` on the caller's thread. It places a task in the actor's private mailbox and returns a future for the eventual answer. Because one executor thread drains that mailbox, `count` has one owner even if many callers submit work at once. Real actors usually accept named messages such as `Increment` and `GetValue`; a typed message protocol makes invalid requests harder to express.

## Applying it safely

An actor fits state with a clear owner: a game character, shopping cart, account workflow, or per-customer event stream. Keep messages small and immutable. Decide whether a reply is required, how failures are reported, and what happens when the mailbox is full. A single actor can become a bottleneck, so partition independent state across actors. Actor isolation prevents data races inside one actor; it does not make a multi-actor operation atomic.
