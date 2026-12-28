---
tags:
  - design-pattern
  - java
  - behavioral
  - visitor
---
# Visitor

## The idea

Visitor adds operations to a group of object types without placing every operation inside every object class. Each element accepts a visitor; the visitor has a method for each element type.

Visitor works best when the element types are fairly stable but new operations are added often, such as reports and transformations over a syntax tree.

## Java example: calculate areas

~~~~java
interface Shape {
  <R> R accept(ShapeVisitor<R> visitor);
}

record Circle(double radius) implements Shape {
  public <R> R accept(ShapeVisitor<R> visitor) {
    return visitor.visitCircle(this);
  }
}

record Rectangle(double width, double height) implements Shape {
  public <R> R accept(ShapeVisitor<R> visitor) {
    return visitor.visitRectangle(this);
  }
}

interface ShapeVisitor<R> {
  R visitCircle(Circle circle);
  R visitRectangle(Rectangle rectangle);
}

final class AreaVisitor implements ShapeVisitor<Double> {
  public Double visitCircle(Circle circle) {
    return Math.PI * circle.radius() * circle.radius();
  }
  public Double visitRectangle(Rectangle rectangle) {
    return rectangle.width() * rectangle.height();
  }
}

final class DescriptionVisitor implements ShapeVisitor<String> {
  public String visitCircle(Circle circle) {
    return "Circle with radius " + circle.radius();
  }
  public String visitRectangle(Rectangle rectangle) {
    return "Rectangle " + rectangle.width() + " by " + rectangle.height();
  }
}

class Demo {
  public static void main(String[] args) {
    Shape shape = new Circle(2);
    System.out.println(shape.accept(new AreaVisitor()));
    System.out.println(shape.accept(new DescriptionVisitor()));
  }
}
~~~~

The shape decides which visit method receives it. The operation stays in a visitor, so AreaVisitor and DescriptionVisitor can be added without adding area or description fields to each shape.

## When it helps

Use Visitor for compiler syntax trees, document structures, or stable object hierarchies with many operations such as printing, exporting, validation, or analysis.

## Benefits and trade-offs

- Add a new operation as a new visitor without changing each element.
- Related logic for an operation is grouped together.
- Adding a new element type requires updating every visitor interface and implementation.
- The pattern can be cumbersome for small hierarchies; modern Java sealed types and pattern matching may be simpler.
- Do not use it when the set of element types changes constantly.

**Repository source:** [visitor](https://github.com/iluwatar/java-design-patterns/tree/master/visitor).
