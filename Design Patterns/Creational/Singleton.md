---
tags:
  - design-pattern
  - java
  - creational
  - singleton
---
# Singleton

## The idea

Singleton restricts a class to one instance and provides a global access point. This can be useful when one process-wide coordinator is truly required, but it is often overused.

## Java example: enum singleton

~~~~java
import java.util.concurrent.atomic.LongAdder;

enum RequestMetrics {
  INSTANCE;

  private final LongAdder handled = new LongAdder();

  void recordHandled() { handled.increment(); }
  long totalHandled() { return handled.sum(); }
}

class Demo {
  public static void main(String[] args) {
    RequestMetrics.INSTANCE.recordHandled();
    System.out.println(RequestMetrics.INSTANCE.totalHandled());
  }
}
~~~~

The enum instance is created once by the JVM. Enum singletons handle serialization safely and are simpler than hand-written double-checked locking.

## When it helps

Use it sparingly for truly process-wide state or a single shared coordinator whose lifecycle is intentionally global. Stateless utility methods often do not need an object at all.

## Benefits and trade-offs

- Provides one shared instance with controlled construction.
- Can be straightforward with an enum.
- Global access hides dependencies and makes tests harder.
- Mutable shared state needs thread-safety and lifecycle rules.
- In application frameworks, dependency injection usually gives one managed instance without forcing global access.

Do not use Singleton just to avoid passing dependencies. A class that receives its collaborators through a constructor is easier to test and understand.

**Repository source:** [singleton](https://github.com/iluwatar/java-design-patterns/tree/master/singleton).
