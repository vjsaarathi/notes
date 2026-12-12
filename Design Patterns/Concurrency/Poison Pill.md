---
tags:
  - design-pattern
  - java
  - concurrency
  - poison-pill
---
# Poison Pill

## The idea

A Poison Pill is a special queue message that tells a consumer to shut down after it has finished the work ahead of that message. It provides an orderly stop signal in a producer-consumer system.

## Java example

~~~~java
import java.util.concurrent.BlockingQueue;

record Work(String value, boolean stop) {
  static Work task(String value) { return new Work(value, false); }
  static Work poison() { return new Work("", true); }
}

final class Worker implements Runnable {
  private final BlockingQueue<Work> queue;
  Worker(BlockingQueue<Work> queue) { this.queue = queue; }

  public void run() {
    try {
      while (true) {
        Work item = queue.take();
        if (item.stop()) return;
        System.out.println("Handling " + item.value());
      }
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
    }
  }
}
~~~~

The producer enqueues Work.poison() after it has stopped submitting ordinary tasks. Because it is FIFO, the worker processes earlier messages first.

## When it helps

Use a poison message to stop queue consumers gracefully after draining queued work.

## Benefits and trade-offs

- Shutdown follows the same queue protocol as normal work.
- Already queued work can finish before the consumer exits.
- Each worker may need its own poison message.
- Ensure the queue has room for shutdown signals and producers have stopped.
- Prefer typed messages over magic strings so ordinary data cannot be mistaken for shutdown.

**Repository source:** [poison-pill](https://github.com/iluwatar/java-design-patterns/tree/master/poison-pill).
