---
tags:
  - design-pattern
  - java
  - data-access
  - lazy-loading
---
# Lazy Loading

## The idea

Lazy Loading delays creating or fetching a value until it is first needed. It can reduce startup work and avoid loading large optional data that many users never view.

## Java example

~~~~java
import java.util.function.Supplier;

final class Profile {
  private final Supplier<String> biographyLoader;
  private String biography;
  private boolean loaded;

  Profile(Supplier<String> loader) { biographyLoader = loader; }

  String biography() {
    if (!loaded) {
      biography = biographyLoader.get();
      loaded = true;
    }
    return biography;
  }
}
~~~~

The separate loaded flag matters if null is a valid result: without it, a null biography would cause a load on every access. A real loader might query a database or read a file.

## When it helps

Use it for large optional details, expensive reports, or resources that are often unused.

## Benefits and trade-offs

- Avoids work and memory for unused data.
- Can make object creation faster.
- First access now has a latency cost that may surprise the caller.
- ORM relations can trigger N+1 queries when loaded one by one.
- Decide how failures, null values, and concurrent first access are handled.

For important latency boundaries, an explicit load method can be clearer than making a getter perform I/O.

**Repository source:** [lazy-loading](https://github.com/iluwatar/java-design-patterns/tree/master/lazy-loading).
