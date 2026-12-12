---
tags:
  - design-pattern
  - java
  - concurrency
  - producer-consumer
---
# Producer-Consumer

## The idea

Producers create work and place it in a queue; consumers take work and process it. The queue separates the two sides, so they do not need to run at the same speed or call one another directly.

## Java example

~~~~java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

final class WorkPipeline {
  private final BlockingQueue<String> queue = new ArrayBlockingQueue<>(10);

  void produce(String item) throws InterruptedException {
    queue.put(item); // Waits when capacity is full.
  }

  String consume() throws InterruptedException {
    return queue.take(); // Waits while the queue is empty.
  }
}
~~~~

Start producers and consumers on separate threads. A bounded queue limits memory and naturally slows producers when consumers fall behind.

## When it helps

Use it for background jobs, logging, file processing, or multi-stage data pipelines.

## Benefits and trade-offs

- Separates work creation from work execution.
- Can use several consumers to increase throughput.
- Queue capacity, ordering, shutdown, and failure behavior must be chosen.
- Multiple consumers may finish tasks in a different order from submission.
- Unbounded queues can convert overload into memory exhaustion.

The queue does not guarantee durability. For important jobs, persist messages in a broker or job store.

**Repository source:** [producer-consumer](https://github.com/iluwatar/java-design-patterns/tree/master/producer-consumer).
