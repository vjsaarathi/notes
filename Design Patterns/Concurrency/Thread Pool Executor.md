---
tags:
  - design-pattern
  - java
  - concurrency
  - thread-pool-executor
---
# Thread Pool Executor

Reuses a controlled number of worker threads for submitted tasks. Use it for request handling, background jobs, and independent parallel work. It controls concurrency and avoids starting one thread per task.

A pool still needs a queue capacity, rejection rule, and shutdown policy. Unbounded queues hide overload; too many workers cause contention; too few can starve when tasks block.

~~~~java
import java.util.concurrent.*;

class Demo {
  public static void main(String[] args) {
    var pool = new ThreadPoolExecutor(
        2, 2, 0L, TimeUnit.MILLISECONDS,
        new ArrayBlockingQueue<>(20),
        new ThreadPoolExecutor.AbortPolicy());
    try {
      Future<Integer> result = pool.submit(() -> 6 * 7);
      System.out.println(result.get());
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
    } catch (ExecutionException | RejectedExecutionException e) {
      System.err.println("Failed or rejected: " + e);
    } finally {
      pool.shutdown();
    }
  }
}
~~~~

Do not create a pool per request. Monitor worker use, queue depth, task duration, and rejections. Separate blocking I/O and CPU-heavy tasks when they compete.

**Repository example:** [thread-pool-executor](https://github.com/iluwatar/java-design-patterns/tree/master/thread-pool-executor).

## Reuse workers and bound work

An executor reuses a group of threads for submitted tasks, avoiding one thread per request. Java separates submission from worker management:

~~~~java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
  Future<Integer> answer = pool.submit(() -> compute());
  System.out.println(answer.get());
} finally { pool.shutdown(); }
~~~~

Choose pool size based on whether work uses CPU or waits on I/O. A fixed thread count with an unbounded queue can still exhaust memory, so consider queue capacity and rejection behavior. Shut down executors you own and handle interruption. Avoid blocking workers while waiting for more tasks queued to the same exhausted pool. Share application-managed executors rather than creating one for every request.
