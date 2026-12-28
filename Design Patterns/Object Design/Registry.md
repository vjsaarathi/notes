---
tags:
  - design-pattern
  - java
  - object-design
  - registry
---
# Registry

## The idea

A Registry is a known place where objects can be registered and retrieved by a key. It is often used for plugins or named domain objects. Unlike a service locator, a registry should have a narrow, explicit purpose.

## Java example: plugin registry

~~~~java
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

interface ExportPlugin {
  String export(String input);
}
record PluginRegistration(String name, ExportPlugin plugin) {}

final class ExportRegistry {
  private final Map<String, ExportPlugin> plugins = new HashMap<>();

  void register(PluginRegistration registration) {
    if (plugins.putIfAbsent(registration.name(), registration.plugin()) != null) {
      throw new IllegalArgumentException("Plugin already registered");
    }
  }

  Optional<ExportPlugin> find(String name) {
    return Optional.ofNullable(plugins.get(name));
  }
}

class Demo {
  public static void main(String[] args) {
    ExportRegistry registry = new ExportRegistry();
    registry.register(new PluginRegistration("plain", input -> input));
    registry.find("plain").ifPresent(p -> System.out.println(p.export("hello")));
  }
}
~~~~

The registry owns the mapping and checks duplicate keys. Clients can look up by name without keeping references to every plugin.

## When it helps

Use a registry for plugins, named strategies, serializers, or domain objects that need lookup by identifier.

## Benefits and trade-offs

- Centralizes registration and lookup.
- Can validate duplicate or missing entries.
- A global mutable registry hides dependencies and makes tests interfere.
- Keep it scoped to the application or module and define when registration is closed.
- If callers simply need a dependency, pass that dependency directly instead of looking it up.

**Repository source:** [registry](https://github.com/iluwatar/java-design-patterns/tree/master/registry).
