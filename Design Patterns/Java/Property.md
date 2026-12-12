---
tags:
  - design-pattern
  - java
  - property
---
# Property

Represents an object's attribute as a value that can be added, changed, or observed dynamically. JavaBeans properties use getters/setters; maps can model truly dynamic fields.

~~~~java
import java.util.*;
final class DynamicRecord {
  private final Map<String,Object> values=new HashMap<>();
  void set(String key,Object value){values.put(key,value);}
  Optional<Object> get(String key){return Optional.ofNullable(values.get(key));}
}
~~~~

Useful for user-defined metadata or flexible configuration. Benefits: adaptable schema. Pitfalls: loses compile-time types and discoverability; validate property names/types, and prefer records or typed classes when the schema is known.

**Repository example:** [property](https://github.com/iluwatar/java-design-patterns/tree/master/property).

## Control how a value changes

A property exposes a value through methods or an observable property, letting a class validate changes or notify observers. A plain Java property can enforce a rule at its boundary:

~~~~java
final class Thermostat {
  private int target;
  int target() { return target; }
  void target(int value) {
    if (value < 5 || value > 35) throw new IllegalArgumentException();
    target = value;
  }
}
~~~~

Use properties when state needs validation, observation, or UI binding. Do not create getters and setters for every field mechanically; exposed mutation makes invariants harder to protect. Prefer immutable values when state should not change. Observable UI properties introduce lifecycle and thread requirements; update them on the proper UI thread and avoid bindings that create feedback loops.
