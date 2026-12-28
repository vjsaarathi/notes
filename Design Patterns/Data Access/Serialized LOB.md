---
tags:
  - design-pattern
  - java
  - data-access
  - serialized-lob
---
# Serialized Large Object (LOB)

## The idea

A Serialized LOB stores a large structured value as one blob, such as a document, snapshot, or opaque preferences object. It works best when the application usually reads and writes the entire value rather than querying inside it.

## Java example

~~~~java
record UserPreferences(String theme, boolean emailAlerts, String homePage) {}
interface BlobStore {
  void put(String key, byte[] bytes);
  byte[] get(String key);
}
final class PreferencesRepository {
  private final BlobStore blobs;
  private final java.util.function.Function<UserPreferences, byte[]> encode;
  private final java.util.function.Function<byte[], UserPreferences> decode;

  PreferencesRepository(BlobStore store,
      java.util.function.Function<UserPreferences, byte[]> encoder,
      java.util.function.Function<byte[], UserPreferences> decoder) {
    blobs = store; encode = encoder; decode = decoder;
  }

  void save(String userId, UserPreferences preferences) {
    blobs.put("preferences/" + userId, encode.apply(preferences));
  }

  UserPreferences load(String userId) {
    return decode.apply(blobs.get("preferences/" + userId));
  }
}
~~~~

The encoding format is injected here so the repository does not depend on a particular serializer.

## When it helps

Use it for large opaque content, saved documents, or snapshots that are not searched field by field.

## Benefits and trade-offs

- Whole-object reads and writes can be simple.
- Schema details remain behind an encoder/decoder boundary.
- Partial updates, indexing, and reporting are difficult.
- Large rows can hurt database performance; binary media often belongs in object storage.
- Version the format and validate blob size and decoding failures.

**Repository source:** [serialized-lob](https://github.com/iluwatar/java-design-patterns/tree/master/serialized-lob).
