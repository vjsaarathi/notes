---
tags:
  - design-pattern
  - java
  - concurrency
  - master-worker
---
# Master-Worker

A master divides work among workers and combines their results. It is useful when tasks are independent and can be processed in parallel.

~~~~java
import java.util.*;
import java.util.concurrent.*;
final class WordCounter {
  Map<String,Long> count(List<String> lines) {
    return lines.parallelStream()
        .flatMap(line -> Arrays.stream(line.split("\\\\s+")))
        .collect(java.util.stream.Collectors.groupingBy(
            String::toLowerCase,java.util.stream.Collectors.counting()));
  }
}
~~~~

Benefits: parallel throughput for large independent work. Pitfalls: task overhead, shared mutable state, uneven partitions, and failure aggregation. Use a sequential implementation for small inputs and measure before parallelizing.

**Repository example:** [master-worker](https://github.com/iluwatar/java-design-patterns/tree/master/master-worker).

## Split independent jobs across workers

A master accepts jobs, places them in a queue, and workers process them independently. The master can gather results or report progress. This fits independent image tiles, batch records, or computations. Java executors already provide worker and queue management:

~~~~java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
  List<Future<Result>> futures = inputs.stream()
      .map(input -> pool.submit(() -> transform(input))).toList();
  for (Future<Result> future : futures) consume(future.get());
} finally { pool.shutdown(); }
~~~~

Use it when jobs can be assigned to any worker and do not need shared mutable state. Define failure, cancellation, ordering, and shutdown behavior. Reading futures in submission order may delay processing completed results; use a completion service when order does not matter. Bound threads and queued tasks to protect memory; never create one thread per job.
