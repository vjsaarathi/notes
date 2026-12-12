---
tags:
  - design-pattern
  - java
  - concurrency
  - fork-join
---
# Fork/Join

Recursively splits a CPU-heavy task into smaller independent tasks, runs them in parallel, then combines results.

~~~~java
import java.util.concurrent.*;
class SumTask extends RecursiveTask<Long> {
  private final int[] values; private final int from,to;
  SumTask(int[] a,int f,int t){values=a;from=f;to=t;}
  protected Long compute() {
    if(to-from<=1000) {
      long sum=0; for(int i=from;i<to;i++) sum+=values[i]; return sum;
    }
    int mid=(from+to)/2;
    var left=new SumTask(values,from,mid);
    var right=new SumTask(values,mid,to);
    left.fork();
    long rightValue=right.compute();
    return left.join()+rightValue;
  }
}
~~~~

Use for large CPU-bound divide-and-conquer work. Benefits: work stealing balances uneven tasks. Pitfalls: tiny tasks spend more time scheduling than computing; shared mutable results cause races; blocking I/O is a poor fit. Choose a threshold by measurement.

**Repository example:** [fork-join](https://github.com/iluwatar/java-design-patterns/tree/master/fork-join).

**Common uses:** Use it for large CPU-bound divide-and-conquer work such as recursive aggregation or search.


## Work stealing in plain language

A fork/join task splits a large computation into independent subtasks (“fork”), then combines their answers (“join”). Idle workers can steal queued work from busy workers, balancing uneven tasks. Java's `ForkJoinPool` and `RecursiveTask` support this model:

~~~~java
class SumTask extends RecursiveTask<Long> {
  private final long[] values; private final int from, to;
  SumTask(long[] v, int f, int t) { values=v; from=f; to=t; }
  protected Long compute() {
    if (to-from <= 1_000) {
      long sum=0; for (int i=from;i<to;i++) sum+=values[i]; return sum;
    }
    int mid=(from+to)/2;
    var left=new SumTask(values,from,mid); left.fork();
    return new SumTask(values,mid,to).compute()+left.join();
  }
}
~~~~

Use for CPU-bound divide-and-conquer work with large enough chunks. Tiny tasks spend more time scheduling than computing; blocking I/O can starve the pool. Avoid shared mutable accumulators and cyclic joins. Prefer ordinary loops when they are clearer.
