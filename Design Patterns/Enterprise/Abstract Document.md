---
tags:
  - design-pattern
  - java
  - enterprise
  - abstract-document
---
# Abstract Document

**Intent:** represent flexible key-value properties through typed views, while allowing different document kinds to expose different property sets. The pattern is useful when documents share a common core but properties can vary by type.

**Use cases:** product catalogs, document metadata, configuration with optional extensions. It can avoid a rigid inheritance hierarchy. **Pitfalls:** dynamic property names lose compile-time discoverability; validate key names and value types carefully; do not use this to hide a stable schema.

~~~~java
import java.util.*;

interface HasProperties {
  Map<String,Object> properties();
  default Optional<String> text(String key) {
    return Optional.ofNullable((String) properties().get(key));
  }
}
final class BookDocument implements HasProperties {
  private final Map<String,Object> values = new HashMap<>();
  public Map<String,Object> properties() { return values; }
  void title(String title) { values.put("title", title); }
  void pages(int count) { values.put("pages", count); }
}
class Demo {
  public static void main(String[] args) {
    var book = new BookDocument();
    book.title("Java Basics");
    System.out.println(book.text("title").orElse("untitled"));
  }
}
~~~~

This is a teaching sketch. A production version should avoid exposing the mutable map, define typed property interfaces, and handle invalid casts explicitly.

**Repository example:** [abstract-document](https://github.com/iluwatar/java-design-patterns/tree/master/abstract-document).
**Benefit:** Benefit: new optional properties can be added without creating a rigid subclass for every document shape.

