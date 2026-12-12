---
tags:
  - design-pattern
  - java
  - architecture
  - service-locator
---
# Service Locator

## The idea

Service Locator provides a central place to look up services by type or name. It decouples a caller from concrete implementations, but makes dependencies less visible than constructor injection.

## Java example

~~~~java
import java.util.HashMap;
import java.util.Map;

interface Clock { long millis(); }

final class Locator {
  private final Map<Class<?>, Object> services = new HashMap<>();

  <T> void register(Class<T> type, T service) {
    services.put(type, service);
  }

  <T> T get(Class<T> type) {
    Object service = services.get(type);
    if (service == null) throw new IllegalStateException("Not registered: " + type);
    return type.cast(service);
  }
}
~~~~

A caller can ask Locator for a Clock, but a reader of the caller's constructor cannot see that dependency. A constructor parameter would make it explicit.

## When it helps

Service Locator may help in legacy plugin systems or environments where components cannot be wired through constructors. It is usually not the first choice for new application code.

## Benefits and trade-offs

- Centralizes service lookup and can support late-bound plugins.
- Callers need not know concrete implementation types.
- Dependencies become hidden and tests need registry setup.
- Global mutable locators make tests order-dependent.
- Prefer dependency injection when the application's object graph is known.

If you must use one, keep it scoped, immutable after startup, and fail clearly on missing registrations.

**Repository source:** [service-locator](https://github.com/iluwatar/java-design-patterns/tree/master/service-locator).
