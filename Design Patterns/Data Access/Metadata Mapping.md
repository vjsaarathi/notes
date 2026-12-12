---
tags:
  - design-pattern
  - java
  - data-access
  - metadata-mapping
---
# Metadata Mapping

## The idea

Metadata Mapping describes how fields in an object correspond to fields in a data store. Mapping information can live in annotations, configuration, or a metadata registry rather than being repeated in every query.

## Java example: an explicit mapping description

~~~~java
import java.util.List;
record FieldMapping(String propertyName, String columnName) {}

final class CustomerMapping {
  private final List<FieldMapping> fields = List.of(
      new FieldMapping("name", "display_name"),
      new FieldMapping("email", "email_address"));

  List<FieldMapping> fields() { return fields; }
}
~~~~

An ORM might inspect this metadata to build queries or translate rows. This sketch keeps the metadata explicit; the framework performs the repeated mapping work.

## When it helps

Use metadata mapping when many types have systematic mappings and a framework can apply those rules consistently.

## Benefits and trade-offs

- Reduces repeated mapping declarations.
- Lets the database schema and object model evolve with fewer direct references.
- Reflection or generated mapping can make behavior less visible.
- Invalid metadata may fail at runtime or startup rather than compile time.
- For a small number of mappings, direct code can be easier to debug.

Annotations are one way to store metadata, not a requirement. The useful idea is having one defined source for mapping rules.

**Repository source:** [metadata-mapping](https://github.com/iluwatar/java-design-patterns/tree/master/metadata-mapping).
