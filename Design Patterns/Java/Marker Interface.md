---
tags:
  - design-pattern
  - java
  - marker-interface
---
# Marker Interface

An empty interface marks that a class has a capability or category, allowing the type system to recognize it.

~~~~java
interface Auditable {}
final class Payment implements Auditable {}
void audit(Object value) {
  if(value instanceof Auditable) System.out.println("record audit event");
}
~~~~

Useful when a capability is meaningful as a type and can be checked at compile time. Benefits: type-safe tagging. Pitfalls: marker annotations may be better when metadata is all that is needed; avoid using markers as vague labels with no defined behavior.

**Repository example:** [marker-interface](https://github.com/iluwatar/java-design-patterns/tree/master/marker-interface).

## Declare a type-level capability

A marker interface has no methods. Implementing it declares that an object belongs to a category or supports a capability; an API can check that type. `Serializable` is a well-known example:

~~~~java
interface Exportable {}
record Invoice(String id, int cents) implements Exportable {}
void export(Object value) {
  if (!(value instanceof Exportable)) throw new IllegalArgumentException();
  // Serialize using the chosen format.
}
~~~~

Use a marker when the fact is stable and meaningful at the type level. If it has behavior, create a normal interface. If metadata changes at runtime, a property or annotation may be clearer. A public marker is not a security boundary because callers can implement it; validate permissions and data separately. Modern frameworks often use annotations for metadata, while marker interfaces can constrain type-safe APIs.
