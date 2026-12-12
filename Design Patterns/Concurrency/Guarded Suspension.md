---
tags:
  - design-pattern
  - java
  - concurrency
  - guarded-suspension
---
# Guarded Suspension

A thread waits until an object's state satisfies a condition, then proceeds. Use it for queues, available resources, and thread coordination. It avoids busy-waiting, but the predicate must be checked in a loop because wakeups may be spurious and another thread may take the resource first.

~~~~java
import java.util.ArrayDeque;
import java.util.Queue;

class MessageBox {
  private final Queue<String> messages = new ArrayDeque<>();

  synchronized void put(String message) {
    messages.add(message);
    notifyAll(); // State changed; readers may proceed.
  }

  synchronized String take() throws InterruptedException {
    while (messages.isEmpty()) wait(); // Releases this monitor.
    return messages.remove();
  }
}
~~~~

Java's BlockingQueue is usually safer in production. The example shows why wait and notify must use the same monitor, and why a while loop protects the condition. Pitfalls include missed notifications, incorrect predicates, and holding locks too long.

**Repository example:** [guarded-suspension](https://github.com/iluwatar/java-design-patterns/tree/master/guarded-suspension).

## Wait only while a condition is false

Guarded Suspension lets a caller wait until an object's condition becomes true. Check the condition while holding the same monitor used for waiting, and always check it in a loop because wake-ups can be spurious:

~~~~java
synchronized Item take() throws InterruptedException {
  while (queue.isEmpty()) wait();
  return queue.remove();
}
synchronized void put(Item item) {
  queue.add(item);
  notifyAll();
}
~~~~

Prefer `BlockingQueue` in real code; it already handles waiting, interruption, and visibility. Use guarded waiting when a caller should wait rather than fail immediately. Every state change that can satisfy the condition must notify waiters, or a thread may sleep forever. Preserve interruption when you cannot propagate it. If waiting cannot help (for example, an operation is invalid in the current state), use a balking response instead.
