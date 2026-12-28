---
tags:
  - design-pattern
  - java
  - data-access
  - version-number
---
# Version Number

## The idea

A Version Number changes whenever a record is updated. Readers can compare versions to detect stale data, prevent lost updates, or decide whether a cached representation is current.

Optimistic locking commonly uses this pattern: a client reads version 4, edits the record, and requests a save only if the stored version is still 4.

## Java example

~~~~java
record InventoryItem(String sku, int quantity, long version) {}
interface InventoryStore {
  boolean updateIfVersionMatches(String sku, int quantity, long expectedVersion);
}
final class InventoryService {
  private final InventoryStore store;
  InventoryService(InventoryStore store) { this.store = store; }

  InventoryItem reserve(InventoryItem item, int units) {
    if (units <= 0 || item.quantity() < units) {
      throw new IllegalArgumentException("Invalid reservation");
    }
    boolean updated = store.updateIfVersionMatches(
        item.sku(), item.quantity() - units, item.version());
    if (!updated) throw new IllegalStateException("Item changed; reload it");
    return new InventoryItem(
        item.sku(), item.quantity() - units, item.version() + 1);
  }
}
~~~~

The store must perform the check and update atomically. In SQL, this is often an UPDATE with both the row ID and expected version in its WHERE clause.

## When it helps

Use version numbers for concurrent edits, HTTP ETags, cache validation, and change tracking.

## Benefits and trade-offs

- Detects stale writes without a long-held lock.
- Makes changes observable through a simple token.
- Every write path must increment the version consistently.
- A version detects a conflict but does not decide how to merge it.
- The database update must compare and increment atomically.

**Repository source:** [version-number](https://github.com/iluwatar/java-design-patterns/tree/master/version-number).
