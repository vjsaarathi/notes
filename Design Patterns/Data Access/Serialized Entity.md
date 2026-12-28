---
tags:
  - design-pattern
  - java
  - data-access
  - serialized-entity
---
# Serialized Entity

## The idea

Serialized Entity stores or transfers an entire entity as a serialized representation. It is convenient for snapshots or opaque messages that are read and written as a whole.

## Java example: explicit versioned save format

~~~~java
record GameSave(int formatVersion, int level, int score) {}

final class GameSaveCodec {
  String encode(GameSave save) {
    return save.formatVersion() + "," + save.level() + "," + save.score();
  }

  GameSave decode(String text) {
    String[] fields = text.split(",");
    int version = Integer.parseInt(fields[0]);
    if (version != 1) throw new IllegalArgumentException("Unsupported save format");
    return new GameSave(version,
        Integer.parseInt(fields[1]),
        Integer.parseInt(fields[2]));
  }
}
~~~~

This small example uses a simple text format so the fields and version are visible. A real format should escape values correctly and validate malformed input.

## When it helps

Use whole-entity serialization for game saves, document snapshots, or payloads that are treated as one opaque unit.

## Benefits and trade-offs

- Saves and loads a complete snapshot with little mapping code.
- Useful when callers do not need to query individual fields.
- Schema evolution and compatibility need explicit versioning.
- Native Java object serialization should not be used for untrusted input.
- Partial updates and database indexing are awkward; use structured columns when fields need querying.

Prefer an explicit format such as JSON or Protocol Buffers for long-lived data and interoperable systems.

**Repository source:** [serialized-entity](https://github.com/iluwatar/java-design-patterns/tree/master/serialized-entity).
