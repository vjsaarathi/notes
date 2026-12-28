---
tags:
  - design-pattern
  - java
  - behavioral
  - servant
---
# Servant

A separate helper performs a common operation for several unrelated objects, avoiding repeated implementation on each target.

~~~~java
interface Movable { void moveTo(int x,int y); }
final class Robot implements Movable {
  int x,y;
  public void moveTo(int x,int y){this.x=x;this.y=y;}
}
final class MovementServant {
  void moveAll(java.util.List<? extends Movable> objects,int x,int y) {
    objects.forEach(o -> o.moveTo(x,y));
  }
}
~~~~

Useful when a consistent operation applies to a group of types that share a small capability. Benefits: centralizes the operation. Pitfalls: servants can become utility dumping grounds; use an interface default method or strategy where more appropriate.

**Repository example:** [servant](https://github.com/iluwatar/java-design-patterns/tree/master/servant).

## Put shared behavior in a helper object

A Servant provides an operation on behalf of several objects that share a capability. For example, a movement service can move different game entities while each entity owns its coordinates:

~~~~java
interface Movable { int x(); int y(); void moveTo(int x, int y); }
final class MovementService {
  void moveRight(Movable item, int amount) {
    item.moveTo(item.x() + amount, item.y());
  }
}
~~~~

Use this when unrelated types need the same operation and inheritance would couple them unnecessarily. Keep the servant focused and preferably stateless. If the operation is intrinsic to one type, a method on that type is simpler. A servant can become a “god service” if unrelated behavior accumulates; split by cohesive responsibility. The servant may coordinate, but the objects should still protect their own invariants.
