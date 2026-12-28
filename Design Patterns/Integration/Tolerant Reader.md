---
tags:
  - design-pattern
  - java
  - integration
  - tolerant-reader
---
# Tolerant Reader

Reads only the fields it needs from an external message and ignores unknown fields, allowing producers to add compatible data over time.

~~~~java
import java.util.Map;
final class ProfileReader {
  String name(Map<String,Object> json) {
    Object raw=json.get("name");
    return raw instanceof String s ? s : "Unknown";
    // Extra keys are deliberately ignored.
  }
}
~~~~

Useful for evolving APIs and event schemas. Benefits: compatible additions do not break old consumers. Pitfalls: being too tolerant can hide misspelled required fields or invalid values; validate required data and version breaking changes.

**Repository example:** [tolerant-reader](https://github.com/iluwatar/java-design-patterns/tree/master/tolerant-reader).

## Accept safe additions, reject bad meaning

A Tolerant Reader consumes a message while depending only on fields it needs. If a producer adds an optional field, an older consumer can continue working:

~~~~java
JsonNode root = mapper.readTree(json);
String id = root.path("id").asText();
String status = root.path("status").asText("UNKNOWN");
~~~~

Use tolerant parsing for additive, backward-compatible changes, but still reject malformed or semantically invalid data. Decide which fields are required, how unknown enum values behave, and which defaults are safe. Excessive tolerance hides producer bugs: defaulting a missing amount to zero can corrupt financial meaning. Count ignored fields when useful, and version contracts when semantics change.
