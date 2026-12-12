---
tags:
  - design-pattern
  - java
  - resilience
  - queue-based-load-leveling
---
# Queue-Based Load Leveling

## The idea

A queue between producers and consumers absorbs short bursts of work. Producers can submit at one rate while workers process at a controlled rate. A bounded queue prevents a burst from consuming unlimited memory.

## Java example

~~~~java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

final class JobQueue {
  private final BlockingQueue<Runnable> jobs = new ArrayBlockingQueue<>(100);

  boolean submit(Runnable job) {
    return jobs.offer(job); // false means capacity is currently full
  }

  Runnable next() throws InterruptedException {
    return jobs.take();
  }
}
~~~~

A worker repeatedly takes a job and runs it. A real queue should decide how to report rejection, whether to retry, and whether jobs must survive process restarts.

## When it helps

Use queue-based leveling for background image processing, notifications, or batch jobs where work may be delayed briefly.

## Benefits and trade-offs

- Smooths short traffic bursts and decouples producer timing.
- Lets worker count be tuned to available resources.
- Queueing increases response latency.
- If arrival rate stays above processing capacity, the queue will fill; adding a queue does not solve sustained overload.
- Choose durability, capacity, expiration, retry, and dead-letter rules explicitly.

**Repository source:** [queue-based-load-leveling](https://github.com/iluwatar/java-design-patterns/tree/master/queue-based-load-leveling).
