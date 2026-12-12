---
tags:
  - design-pattern
  - java
  - concurrency
  - half-sync-half-async
---
# Half-Sync/Half-Async

Separates asynchronous event arrival from synchronous business processing, with a queue between them. It helps servers accept many events while controlling how much blocking work runs at once.

~~~~java
import java.util.concurrent.*;

class RequestService implements AutoCloseable {
  private final BlockingQueue<String> requests = new ArrayBlockingQueue<>(100);
  private final ExecutorService worker = Executors.newSingleThreadExecutor();

  RequestService() {
    worker.submit(() -> {
      try {
        while (!Thread.currentThread().isInterrupted()) {
          handle(requests.take());
        }
      } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
      }
    });
  }

  boolean accept(String request) { return requests.offer(request); }
  private void handle(String request) { System.out.println("Process " + request); }
  public void close() { worker.shutdownNow(); }
}
~~~~

The fast-facing accept method returns false when overloaded instead of blocking. Production designs need a shutdown protocol, failure reporting, and queue metrics. A queue creates a handoff, not extra capacity. **Trade-offs:** queued work adds latency and may be lost on process failure unless persisted; a single worker limits throughput.

**Repository example:** [half-sync-half-async](https://github.com/iluwatar/java-design-patterns/tree/master/half-sync-half-async).
