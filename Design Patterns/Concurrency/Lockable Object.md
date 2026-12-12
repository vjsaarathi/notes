---
tags:
  - design-pattern
  - java
  - concurrency
  - lockable-object
---
# Lockable Object

Controls access to an object through an explicit lock/unlock protocol so only one caller uses a protected resource at a time.

~~~~java
import java.util.concurrent.locks.*;
final class Printer {
  private final Lock lock=new ReentrantLock();
  void print(String page) {
    lock.lock();
    try { System.out.println(page); }
    finally { lock.unlock(); }
  }
}
~~~~

Useful for coordinating access to non-thread-safe resources. Benefits: lock policy is centralized. Pitfalls: forgetting unlock can deadlock callers, so use finally or tryLock with a timeout. Prefer higher-level concurrent collections when possible; do not expose raw locks unnecessarily.

**Repository example:** [lockable-object](https://github.com/iluwatar/java-design-patterns/tree/master/lockable-object).

## Keep locking rules with the protected data

A lockable object combines data with the synchronization required to use it safely. Callers should not have to guess which external lock protects the resource. If explicit locking is required, use `try/finally`:

~~~~java
lock.lock();
try { balance -= amount; }
finally { lock.unlock(); }
~~~~

This is useful when an invariant spans multiple operations on one object. Keep the critical section short and document lock ordering if multiple locks are needed. Calling external code while holding a lock risks deadlock. Better still, expose thread-safe methods that keep the lock private, so callers cannot forget to unlock. A public lock is not a substitute for a clear safe API.
