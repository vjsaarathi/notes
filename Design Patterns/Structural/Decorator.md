---
tags:
  - design-pattern
  - java
  - structural
  - decorator
---
# Decorator

## The idea

Decorator wraps an object with another object that implements the **same interface**. The wrapper delegates the main work and adds behavior around it. Wrappers can be stacked, so behavior can be chosen when the program runs instead of built into a subclass.

Java's input/output streams use this idea: a stream can be wrapped with buffering, data conversion, or compression while callers still read from a stream.

## Java example: composing message decorations

~~~~java
interface Message {
  String text();
}

final class PlainMessage implements Message {
  private final String value;
  PlainMessage(String value) { this.value = value; }
  public String text() { return value; }
}

abstract class MessageDecorator implements Message {
  protected final Message inner;
  MessageDecorator(Message inner) { this.inner = inner; }
}

final class Uppercase extends MessageDecorator {
  Uppercase(Message inner) { super(inner); }
  public String text() { return inner.text().toUpperCase(); }
}

final class Bracketed extends MessageDecorator {
  Bracketed(Message inner) { super(inner); }
  public String text() { return "[" + inner.text() + "]"; }
}

class Demo {
  public static void main(String[] args) {
    Message message = new Bracketed(
        new Uppercase(new PlainMessage("hello")));
    System.out.println(message.text()); // [HELLO]
  }
}
~~~~

Each decorator has the same Message contract as the object it wraps. The order matters: uppercasing before or after other transformations can produce different output. A new decoration does not require changing PlainMessage or creating subclasses for every combination.

## When it helps

Use Decorator for optional logging, compression, encryption, buffering, metrics, retries, or formatting around an existing interface.

## Benefits and trade-offs

- Add or combine behavior at runtime.
- Keep the original class focused.
- Avoid a subclass for every behavior combination.
- Wrapper order affects results and can make debugging harder.
- Deep wrapper chains add method calls and indirection.
- If behavior is always required, putting it directly in a cohesive implementation may be simpler.

## Distinguish it from similar patterns

Decorator keeps the same interface and adds behavior. Adapter changes the interface to match what a client expects. Proxy keeps the interface but controls access to the real object. Facade offers a simpler interface to a subsystem.

**Repository source:** [decorator](https://github.com/iluwatar/java-design-patterns/tree/master/decorator).
