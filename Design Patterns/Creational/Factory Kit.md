---
tags:
  - design-pattern
  - java
  - creational
  - factory-kit
---
# Factory Kit

## The idea

Factory Kit combines product interfaces with a registry of creation functions. The registry associates a key with a factory, then creates products through the shared product interface. It is helpful when creation choices are configured at startup or contributed by plugins.

## Java example

~~~~java
import java.util.HashMap;
import java.util.Map;
import java.util.function.Supplier;

interface Message {
  String text();
}
record PlainMessage(String text) implements Message {}
record AlertMessage(String text) implements Message {}

final class MessageKit {
  private final Map<String, Supplier<Message>> makers = new HashMap<>();

  void register(String key, Supplier<Message> maker) {
    if (makers.putIfAbsent(key, maker) != null) {
      throw new IllegalArgumentException("Duplicate key: " + key);
    }
  }

  Message create(String key) {
    Supplier<Message> maker = makers.get(key);
    if (maker == null) throw new IllegalArgumentException("Unknown kind: " + key);
    return maker.get();
  }
}

class Demo {
  public static void main(String[] args) {
    MessageKit kit = new MessageKit();
    kit.register("plain", () -> new PlainMessage("Hello"));
    kit.register("alert", () -> new AlertMessage("Check this"));
    System.out.println(kit.create("alert").text());
  }
}
~~~~

The kit stores creation behavior instead of product instances, so each call can create a fresh product. Registering new behavior does not require changing a switch statement.

## When it helps

Use it for plugin registries, configurable serializers, or a fixed set of factories assembled during application startup.

## Benefits and trade-offs

- New product kinds can be registered independently.
- Duplicate and unknown keys can be checked at one boundary.
- Key errors are detected at runtime; prefer enums or typed keys when the set is known.
- A mutable global registry harms test isolation; keep the kit scoped and configure it once.

**Repository source:** [factory-kit](https://github.com/iluwatar/java-design-patterns/tree/master/factory-kit).
