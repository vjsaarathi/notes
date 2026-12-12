---
tags:
  - design-pattern
  - java
  - concurrency
  - reactor
---
# Reactor

Uses an event demultiplexer to wait for readiness, then dispatches each event to a handler. This lets a small number of threads manage many I/O connections.

~~~~java
interface EventHandler { void handle(); }
final class Reactor {
  private final java.util.Map<String,EventHandler> handlers=new java.util.HashMap<>();
  void register(String key,EventHandler h){handlers.put(key,h);}
  void onReady(String key){handlers.get(key).handle();}
}
~~~~

Useful for network servers with many mostly idle connections. Benefits: avoids one thread per connection. Pitfalls: event-loop handlers must not block; state and backpressure need care. In Java, NIO frameworks such as Netty provide robust reactor implementations.

**Repository example:** [reactor](https://github.com/iluwatar/java-design-patterns/tree/master/reactor).

## Dispatch I/O events without one thread per connection

Reactor waits for readiness events from many channels and dispatches each to a handler. A small number of event-loop threads can manage many connections because they do not block while waiting. This is the model behind Java NIO servers and asynchronous networking frameworks.

Handlers should perform a small amount of ready I/O, update state, and return quickly. Offload blocking database calls or long CPU tasks to bounded worker pools; blocking the event loop stalls every connection assigned to it. Reactor suits high-concurrency I/O, but callback state can be harder to debug than synchronous code. Prefer a mature framework such as Netty or the platform server rather than hand-writing selectors unless low-level control is essential. Handle partial reads, cancellation, and backpressure.
