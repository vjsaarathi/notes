---
tags:
  - design-pattern
  - java
  - messaging
  - event-queue
---
# Event Queue

## The idea

Event Queue stores events until a consumer is ready to process them. The producer can return without waiting for the consumer's work to finish.

## Java example

~~~~java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

final class EmailQueue {
  private final BlockingQueue<String> addresses = new ArrayBlockingQueue<>(50);

  void enqueue(String address) throws InterruptedException {
    addresses.put(address); // Waits if the bounded queue is full.
  }

  String nextAddress() throws InterruptedException {
    return addresses.take(); // Waits until a message is ready.
  }
}
~~~~

A worker can call nextAddress() and send each email. The bounded queue applies backpressure when producers outpace the worker.

## When it helps

Use an event queue for background jobs, email delivery, or smoothing short bursts of work.

## Benefits and trade-offs

- Decouples when work is requested from when it is completed.
- Can absorb temporary bursts and support multiple workers.
- An in-memory queue loses pending work if the process exits.
- Set capacity, retry, poison-message, and shutdown behavior.
- If work must survive a crash, use a durable broker or persistent job store.

**Repository source:** [event-queue](https://github.com/iluwatar/java-design-patterns/tree/master/event-queue).

## Separate event production from processing

An Event Queue stores work until a consumer is ready. The producer adds an event, and a worker later removes it, allowing the two sides to run at different speeds. An in-process Java example uses `BlockingQueue`; distributed systems use a durable broker:

~~~~java
BlockingQueue<String> queue = new ArrayBlockingQueue<>(100);
queue.put("invoice:42");
String job = queue.take();
~~~~

Use it for background jobs, burst smoothing, and module separation. Define durability, ordering, acknowledgement, retries, duplicate delivery, and poison-message handling. A bounded queue must say what producers do when full. An in-memory queue loses items on restart; brokers add operations and schema management. A queue distributes items among consumers in a group; publish-subscribe broadcasts to separate subscribers.
