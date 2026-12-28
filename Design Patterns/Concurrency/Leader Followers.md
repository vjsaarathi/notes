---
tags:
  - design-pattern
  - java
  - concurrency
  - leader-followers
---
# Leader/Followers

Workers take turns waiting for the next event and processing it, rather than dedicating one permanent dispatcher thread to hand off every event.

~~~~java
import java.util.concurrent.*;
final class EventPool {
  private final BlockingQueue<Runnable> events=new LinkedBlockingQueue<>();
  void submit(Runnable event){events.offer(event);}
  void startWorker() {
    new Thread(() -> {
      try {
        while(!Thread.currentThread().isInterrupted()) events.take().run();
      } catch(InterruptedException e){Thread.currentThread().interrupt();}
    }).start();
  }
}
~~~~

Useful in high-throughput event systems where dispatch overhead matters. The sketch shows workers competing for events, not full leader promotion. Prefer ExecutorService unless profiling justifies the coordination complexity. Pitfalls include starvation and shutdown coordination.

**Repository example:** [leader-followers](https://github.com/iluwatar/java-design-patterns/tree/master/leader-followers).
**Benefit:** Benefit: worker threads can rotate through waiting and event handling without one dedicated dispatcher handoff for every event.


## Share event waiting without waking every worker

A group of threads shares event sources. One thread becomes leader and waits for the next event. Once it receives the event, it processes it and promotes another thread to wait. This avoids waking every worker for the same event, reducing contention in some event-driven servers. Leadership is a temporary role, not a permanent manager.

This low-level pattern is useful in networking libraries when event dispatch is a measured bottleneck. It is complex to implement: handoff, cancellation, fairness, and shutdown all need careful coordination. Prefer a proven framework's event loop unless profiling justifies custom code. Keep handlers short; a slow handler delays handoff. Send long work to a separate bounded worker pool.
