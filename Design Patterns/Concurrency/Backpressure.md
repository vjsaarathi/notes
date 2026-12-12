---
tags:
  - design-pattern
  - java
  - concurrency
  - backpressure
---
# Backpressure

## The idea

Backpressure makes a producer slow down, wait, or reject work when consumers cannot keep up. It communicates capacity upstream instead of allowing an unbounded backlog to build.

## Java example: bounded queue with explicit rejection

~~~~java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

final class EventBuffer {
  private final BlockingQueue<String> queue = new ArrayBlockingQueue<>(3);

  boolean offer(String event) {
    return queue.offer(event); // false means apply overload policy
  }

  String take() throws InterruptedException {
    return queue.take();
  }
}
~~~~

The caller decides what to do when offer returns false: retry later, reject the request, drop a low-priority event, or persist it. BlockingQueue.put would instead make the producer wait until capacity becomes available.

## When it helps

Use backpressure for event streams, upload pipelines, message consumers, or any boundary where arrival rate can exceed processing capacity.

## Benefits and trade-offs

- Keeps memory bounded and makes overload visible.
- Protects downstream consumers from being overwhelmed.
- Rejection or waiting must be propagated to the caller.
- Blocking an event-loop thread can stall unrelated work.
- A buffer cannot fix sustained overload; scale capacity or reduce demand.

Reactive Streams in Java Flow expresses demand through Subscription.request(n), allowing a consumer to signal how many items it is ready to receive.

**Repository source:** [backpressure](https://github.com/iluwatar/java-design-patterns/tree/master/backpressure).
