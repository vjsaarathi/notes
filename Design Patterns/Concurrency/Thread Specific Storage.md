---
tags:
  - design-pattern
  - java
  - concurrency
  - thread-specific-storage
---
# Thread-Specific Storage

Gives each thread its own value under a shared key; Java provides ThreadLocal. It can simplify older synchronous call stacks or isolate a per-thread formatter, but explicit parameters are easier to reason about in modern code.

~~~~java
final class RequestContext {
  private static final ThreadLocal<String> REQUEST_ID = new ThreadLocal<>();
  static void set(String id) { REQUEST_ID.set(id); }
  static String get() { return REQUEST_ID.get(); }
  static void clear() { REQUEST_ID.remove(); }
}

class Handler {
  void handle(String id) {
    RequestContext.set(id);
    try {
      process();
    } finally {
      RequestContext.clear(); // Worker threads are reused.
    }
  }
  private void process() { System.out.println(RequestContext.get()); }
}
~~~~

Always remove values in a finally block with thread pools, or one request's data may leak into the next. ThreadLocal does not automatically follow work to a different asynchronous thread. Avoid large or sensitive stored values.

**Repository example:** [thread-specific-storage](https://github.com/iluwatar/java-design-patterns/tree/master/thread-specific-storage).

**Common uses:** Use it for request metadata in synchronous code that cannot easily pass context through every method.


## Isolate context per worker thread

Thread Specific Storage keeps a separate value for each thread, often with Java's `ThreadLocal`. It can carry a trace ID through layers that cannot easily pass an argument:

~~~~java
private static final ThreadLocal<String> TRACE = new ThreadLocal<>();
try {
  TRACE.set("req-123");
  handleRequest();
} finally { TRACE.remove(); }
~~~~

Always remove values when work finishes, especially in thread pools where a worker handles different users over time. Otherwise context can leak between requests or stay in memory. Thread-local state does not automatically follow asynchronous work to another thread. Prefer explicit parameters when practical; use thread-local context mainly at infrastructure boundaries such as logging, and make lifetime and cleanup visible.
