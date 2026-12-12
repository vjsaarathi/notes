---
tags:
  - design-pattern
  - java
  - behavioral
  - acyclic-visitor
---
# Acyclic Visitor

Adds operations to a type hierarchy while reducing the requirement that every element know every visitor type. Unlike classic Visitor, element types can support optional visitor interfaces, so adding a new visitor need not always modify the entire hierarchy.

~~~~java
interface ShapeVisitor {
  void visit(Circle circle);
}
interface Element { void accept(Object visitor); }
record Circle(double radius) implements Element {
  public void accept(Object visitor) {
    if(visitor instanceof ShapeVisitor v) v.visit(this);
  }
}
final class AreaPrinter implements ShapeVisitor {
  public void visit(Circle c){System.out.println(Math.PI*c.radius()*c.radius());}
}
~~~~

Useful for extensible plugin hierarchies. Pitfalls: runtime type checks replace some compile-time guarantees; unsupported visitors may be silently ignored. Use classic Visitor when the set of element types is stable and exhaustive handling is more valuable.

**Repository example:** [acyclic-visitor](https://github.com/iluwatar/java-design-patterns/tree/master/acyclic-visitor).
**Benefit:** Benefit: optional visitor capabilities let independently developed element types accept only operations they understand.


## Why “acyclic”?

Classic Visitor often makes every element depend on one visitor interface listing every element type. Adding a new element then forces many visitor implementations to change. Acyclic Visitor splits capabilities into small interfaces so a visitor can support only the element types it understands. An element checks whether the supplied visitor has the capability and can use a safe default if it does not:

~~~~java
interface Shape { void accept(ShapeVisitor visitor); }
interface ShapeVisitor {}
interface CircleVisitor extends ShapeVisitor { void visit(Circle circle); }
final class Circle implements Shape {
  public void accept(ShapeVisitor visitor) {
    if (visitor instanceof CircleVisitor cv) cv.visit(this);
  }
}
~~~~

This can help plugin systems or libraries where clients add operations independently. The costs are runtime capability checks and more interfaces; unsupported visits can be silently skipped unless the contract specifies that behavior. If element types are stable and every operation must support each type, ordinary Visitor is simpler. If element types change constantly, polymorphic methods or pattern matching may be easier to maintain.
