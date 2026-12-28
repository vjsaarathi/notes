---
tags:
  - design-pattern
  - java
  - creational
  - factory
---
# Simple Factory

## The idea

A Simple Factory centralizes the choice and creation of concrete objects in one method or class. It is a useful small pattern even though it is not one of the original GoF patterns.

## Java example

~~~~java
interface Shape { double area(); }
record Circle(double radius) implements Shape {
  public double area() { return Math.PI * radius * radius; }
}
record Square(double side) implements Shape {
  public double area() { return side * side; }
}

final class ShapeFactory {
  static Shape create(String kind, double size) {
    return switch (kind) {
      case "circle" -> new Circle(size);
      case "square" -> new Square(size);
      default -> throw new IllegalArgumentException("Unknown shape: " + kind);
    };
  }
}

class Demo {
  public static void main(String[] args) {
    Shape shape = ShapeFactory.create("circle", 2);
    System.out.println(shape.area());
  }
}
~~~~

The caller asks for the abstraction Shape and the factory handles the constructor choice. In production, validate inputs and consider using an enum instead of raw strings.

## When it helps

Use it when several call sites would otherwise duplicate the same object-selection conditional.

## Benefits and trade-offs

- Construction logic is in one place.
- Callers do not need to know concrete implementation classes.
- Every new product choice may add another branch to the factory.
- For a small stable set, a switch is easy to understand; for plugins, use registration or Factory Method.

**Repository source:** [factory](https://github.com/iluwatar/java-design-patterns/tree/master/factory).
