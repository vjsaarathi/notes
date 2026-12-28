---
tags:
  - design-pattern
  - java
  - resource-management
  - object-pool
---
# Object Pool

Keeps a bounded set of reusable expensive objects and lends them to callers. Use only when creation cost is significant and objects can be safely reset.

~~~~java
import java.util.concurrent.*;
final class ConnectionPool {
  private final BlockingQueue<StringBuilder> free=new ArrayBlockingQueue<>(4);
  ConnectionPool(){for(int i=0;i<4;i++) free.add(new StringBuilder());}
  StringBuilder borrow() throws InterruptedException{return free.take();}
  void release(StringBuilder item) {
    item.setLength(0); // Reset before reuse.
    if(!free.offer(item)) throw new IllegalStateException("foreign or duplicate return");
  }
}
~~~~

Benefits: bounded resource use and reuse. Pitfalls: leaked leases, returning the same object twice, stale state, and contention. Use try/finally or AutoCloseable leases. Modern allocation/GC is often cheaper than pooling ordinary objects.

**Repository example:** [object-pool](https://github.com/iluwatar/java-design-patterns/tree/master/object-pool).

**Common uses:** Use it only when profiling shows that creating a costly reusable resource is a bottleneck.


## Reuse expensive, limited resources

An Object Pool keeps reusable objects ready to borrow and return. It can reduce creation cost for expensive resources such as database connections, but ordinary Java objects are often cheaper to allocate than to pool:

~~~~java
try (Connection connection = dataSource.getConnection()) {
  // The pool returns the connection when it is closed.
}
~~~~

Prefer a mature library-managed pool. Set maximum size, wait timeout, leak detection, validation, and exhaustion behavior. Reset borrowed objects before reuse or state can leak between callers. Pools can add contention and hide leaks. Use them for scarce expensive resources, and size them to the downstream system's capacity rather than simply matching the number of app threads.
