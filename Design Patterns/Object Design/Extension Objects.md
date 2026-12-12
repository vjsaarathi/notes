---
tags:
  - design-pattern
  - java
  - object-design
  - extension-objects
---
# Extension Objects

## The idea

Extension Objects add optional capabilities to an object through separate extension instances, instead of adding every possible method to one base class. This can help when a stable object family needs capabilities that only some users of the family require.

## Java example: ask a document for a capability

~~~~java
interface Printable {
  String print();
}
interface Exportable {
  byte[] export();
}
interface Document {
  <T> T extension(Class<T> type);
}
final class TextDocument implements Document, Printable, Exportable {
  public <T> T extension(Class<T> type) {
    if (type.isInstance(this)) return type.cast(this);
    return null;
  }
  public String print() { return "Hello"; }
  public byte[] export() {
    return print().getBytes(java.nio.charset.StandardCharsets.UTF_8);
  }
}

class Demo {
  public static void main(String[] args) {
    Document document = new TextDocument();
    Exportable export = document.extension(Exportable.class);
    if (export != null) System.out.println(export.export().length);
  }
}
~~~~

The caller asks for a capability and checks whether it is supported. A production API could use Optional<T> rather than null and define how extensions are registered.

## When it helps

Use it for plugin-like capabilities, optional export features, or framework objects whose supported operations vary by implementation.

## Benefits and trade-offs

- Optional features do not clutter a universal interface.
- Capabilities can be added without creating every combination of subclasses.
- Dynamic capability lookup weakens compile-time guarantees.
- Unsupported capabilities need a clear response.
- If all implementations should support a capability, put it directly in the main interface instead.

**Repository source:** [extension-objects](https://github.com/iluwatar/java-design-patterns/tree/master/extension-objects).
