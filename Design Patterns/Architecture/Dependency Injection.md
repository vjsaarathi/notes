---
tags:
  - design-pattern
  - java
  - architecture
  - dependency-injection
---
# Dependency Injection

## The idea

Dependency Injection means an object receives the collaborators it needs from the outside instead of constructing them itself or searching for them globally. The class still uses its dependencies; another part of the application supplies them.

Constructor injection is usually the clearest form because it makes required dependencies visible and prevents the object from being created half-configured.

## Java example: substituting a clock

~~~~java
interface Clock {
  long currentTimeMillis();
}

final class SystemClock implements Clock {
  public long currentTimeMillis() {
    return System.currentTimeMillis();
  }
}

final class ExpirationPolicy {
  private final Clock clock;
  private final long expiresAt;

  ExpirationPolicy(Clock clock, long expiresAt) {
    this.clock = clock;
    this.expiresAt = expiresAt;
  }

  boolean isExpired() {
    return clock.currentTimeMillis() >= expiresAt;
  }
}

final class FixedClock implements Clock {
  private final long now;
  FixedClock(long now) { this.now = now; }
  public long currentTimeMillis() { return now; }
}

class Demo {
  public static void main(String[] args) {
    ExpirationPolicy policy = new ExpirationPolicy(new FixedClock(100), 90);
    System.out.println(policy.isExpired()); // true, deterministic in a test
  }
}
~~~~

ExpirationPolicy does not decide whether time comes from the system clock, a test clock, or another source. The composition root (often the application's startup code or a dependency-injection framework) builds the object graph and passes the chosen Clock.

## When it helps

Use injection for external dependencies such as clocks, databases, HTTP clients, file systems, message publishers, and policies that need multiple implementations.

## Benefits and trade-offs

- Dependencies are explicit and easier to replace in tests.
- Business logic stays independent from concrete infrastructure.
- Construction is centralized, which helps manage a larger object graph.
- Too many interfaces for trivial collaborators create unnecessary ceremony.
- A large constructor can reveal that a class has too many responsibilities.
- Field injection hides requirements and can leave objects partially initialized; prefer constructor injection for required collaborators.

Dependency Injection is a technique. A DI framework may automate object construction, but the pattern works without a framework.

**Repository source:** [dependency-injection](https://github.com/iluwatar/java-design-patterns/tree/master/dependency-injection).
