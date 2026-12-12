---
tags:
  - design-pattern
  - java
  - creational
  - monostate
---
# Monostate

## The idea

Monostate allows many objects to be constructed, but stores their state in static fields so all instances observe the same values. Unlike Singleton, it does not restrict instance creation; it makes the state shared.

## Java example

~~~~java
final class SharedCounter {
  private static int count;

  void increment() {
    synchronized (SharedCounter.class) {
      count++;
    }
  }

  int value() {
    synchronized (SharedCounter.class) {
      return count;
    }
  }
}

class Demo {
  public static void main(String[] args) {
    SharedCounter first = new SharedCounter();
    SharedCounter second = new SharedCounter();
    first.increment();
    System.out.println(second.value()); // also sees 1
  }
}
~~~~

The two objects are different references, but both methods access the same class-level variable. The synchronized blocks protect increments and reads from concurrent races.

## When it helps

Monostate is rarely needed. It may fit when APIs require callers to construct instances but all instances must represent one shared process-wide state.

## Benefits and trade-offs

- Preserves a normal public constructor while sharing state.
- Hides the shared-state rule from the object reference, which is also its main cost.
- Static mutable state makes tests interfere and complicates reset.
- Every access to shared state must follow a consistent thread-safety policy.
- Prefer an explicit shared object or injected service when possible.

**Repository source:** [monostate](https://github.com/iluwatar/java-design-patterns/tree/master/monostate).
