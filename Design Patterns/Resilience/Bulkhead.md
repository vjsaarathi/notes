---
tags:
  - design-pattern
  - java
  - resilience
  - bulkhead
---
# Bulkhead

**Intent.** Partition resources so one slow dependency cannot consume every thread or connection needed by the rest of the application. The name comes from ship compartments that contain flooding.

**Use it for:** isolating calls to unrelated downstream services or workloads with different latency profiles.

**Benefits:** limits blast radius and keeps capacity for healthy work. **Pitfalls:** each pool uses memory and threads; too-small pools reject normal bursts; too-large pools defeat isolation. Bulkheads limit resource use but do not make slow work fast.

## Java example: separate bounded pools

~~~~java
import java.util.concurrent.*;

final class DependencyCalls implements AutoCloseable {
  private final ExecutorService catalog = Executors.newFixedThreadPool(4);
  private final ExecutorService billing = Executors.newFixedThreadPool(2);

  <T> Future<T> catalog(Callable<T> task) { return catalog.submit(task); }
  <T> Future<T> billing(Callable<T> task) { return billing.submit(task); }

  public void close() {
    catalog.shutdown();
    billing.shutdown();
  }
}
~~~~

Now a stuck catalog call cannot occupy billing's worker threads. But separate executors alone are not enough: use timeouts, bound queued tasks (for example ThreadPoolExecutor with a bounded queue), define rejection behavior, and observe queue depth and saturation.

For lightweight tasks, a semaphore can cap concurrent calls without a dedicated pool. Choose isolation by failure domain, not by every method.

**Repository example:** [microservices-bulkhead](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-bulkhead).
