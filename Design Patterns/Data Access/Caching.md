---
tags:
  - design-pattern
  - java
  - data-access
  - caching
---
# Caching

## The idea

A cache stores a reusable result in faster storage so the application can avoid repeating an expensive lookup or calculation. A common approach is **cache-aside**: check the cache, load on a miss, then store the result.

## Java example: cache-aside lookup

~~~~java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;

interface UserStore {
  String loadName(long userId);
}
final class CachedUserNames {
  private final UserStore store;
  private final ConcurrentMap<Long, String> cache = new ConcurrentHashMap<>();

  CachedUserNames(UserStore store) { this.store = store; }

  String name(long id) {
    return cache.computeIfAbsent(id, store::loadName);
  }

  void invalidate(long id) {
    cache.remove(id);
  }
}
~~~~

The first lookup loads from the store; later calls reuse the value until invalidated. A production cache normally also needs expiry, size limits, and metrics.

## When it helps

Use caching when reads repeat and the cost of recomputing or loading is significant. Examples include reference data, rendered pages, and remote lookups.

## Benefits and trade-offs

- Can reduce latency and load on a database or service.
- Can reuse expensive computed values.
- Cached values can become stale; define invalidation or expiry.
- A cache stampede can send many simultaneous misses to the backend.
- Unbounded keys consume memory; use a bounded cache in long-running processes.
- For writes, decide whether to update the cache, invalidate it, or use a write-through policy.

Measure hit rate and end-to-end latency. A cache that mostly misses adds complexity without helping.

**Repository source:** [caching](https://github.com/iluwatar/java-design-patterns/tree/master/caching).
