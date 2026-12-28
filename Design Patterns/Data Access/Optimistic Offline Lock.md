---
tags:
  - design-pattern
  - java
  - data-access
  - optimistic-offline-lock
---
# Optimistic Offline Lock

## The idea

Optimistic Offline Lock lets a user read and edit data without holding a database lock for the entire time. At save time, the system checks whether the record changed since it was read. If it did, the save is rejected as a conflict.

A version number is a common mechanism. The important step is an atomic “update only if version still matches” operation.

## Java example

~~~~java
record Document(long id, String text, long version) {}
interface DocumentStore {
  Document load(long id);
  boolean updateIfVersionMatches(long id, String newText, long expectedVersion);
}
final class EditDocument {
  private final DocumentStore store;
  EditDocument(DocumentStore store) { this.store = store; }

  Document save(long id, String newText) {
    Document original = store.load(id);
    boolean updated = store.updateIfVersionMatches(
        id, newText, original.version());

    if (!updated) {
      throw new IllegalStateException("Document changed; reload and merge");
    }
    return new Document(id, newText, original.version() + 1);
  }
}
~~~~

A SQL implementation typically runs an update with a condition like WHERE id = ? AND version = ?, increments the version, and checks whether one row was updated. If another writer changed it first, zero rows match.

## When it helps

Use optimistic locking when conflicts are uncommon and holding a lock while a person edits would be impractical.

## Benefits and trade-offs

- Avoids long-lived locks and keeps concurrent reads available.
- Detects lost updates instead of silently overwriting another person's work.
- Callers need a conflict message and a retry/merge path.
- High-conflict workloads may waste many attempts; pessimistic locking may fit better.
- The version check and update must be one atomic database operation.

**Repository source:** [optimistic-offline-lock](https://github.com/iluwatar/java-design-patterns/tree/master/optimistic-offline-lock).
