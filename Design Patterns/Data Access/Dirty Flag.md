---
tags:
  - design-pattern
  - java
  - data-access
  - dirty-flag
---
# Dirty Flag

## The idea

A Dirty Flag records whether data has changed since a cached result was computed or persisted. When clean, reuse the existing result; when dirty, recompute or save and then mark clean.

## Java example

~~~~java
final class Cart {
  private int subtotalCents;
  private boolean totalDirty = true;
  private int cachedTotalCents;

  void addItem(int priceCents) {
    if (priceCents < 0) throw new IllegalArgumentException();
    subtotalCents += priceCents;
    totalDirty = true;
  }

  int totalCents() {
    if (totalDirty) {
      cachedTotalCents = subtotalCents; // Add tax/discount calculations here.
      totalDirty = false;
    }
    return cachedTotalCents;
  }
}
~~~~

The flag is invalidated whenever an input to the derived value changes. A forgotten invalidation would return stale data.

## When it helps

Use a dirty flag when recalculation or persistence is costly and unchanged data is read repeatedly.

## Benefits and trade-offs

- Avoids repeated work for unchanged state.
- Makes the need to refresh explicit.
- Every mutation must mark the right values dirty; missing one creates stale results.
- With multiple derived values, invalidation dependencies can become hard to maintain.
- Add synchronization if multiple threads can edit and read the same object.

Do not add caching and invalidation to a cheap calculation before measuring performance.

**Repository source:** [dirty-flag](https://github.com/iluwatar/java-design-patterns/tree/master/dirty-flag).
