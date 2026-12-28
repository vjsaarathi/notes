---
tags:
  - design-pattern
  - java
  - behavioral
  - double-dispatch
---
# Double Dispatch

## The idea

Double Dispatch selects behavior based on the runtime types of **two** objects. In Java, overloaded method selection is normally based on the compile-time type of the argument. The pattern uses a first dynamic call to reveal one object's type and a second dynamic call to select behavior for the other.

This can be useful when two different hierarchies interact, such as shapes colliding or a document being exported to different formats.

## Java example: choosing collision behavior

~~~~java
interface Shape {
  void collideWith(Shape other);
  void collideWith(Ball ball);
  void collideWith(Wall wall);
}

final class Ball implements Shape {
  public void collideWith(Shape other) {
    other.collideWith(this); // Pass this as Ball, selecting the Ball overload
  }
  public void collideWith(Ball ball) {
    System.out.println("Two balls bounce apart");
  }
  public void collideWith(Wall wall) {
    System.out.println("Ball bounces off wall");
  }
}

final class Wall implements Shape {
  public void collideWith(Shape other) {
    other.collideWith(this); // Pass this as Wall
  }
  public void collideWith(Ball ball) {
    System.out.println("Ball hits a wall");
  }
  public void collideWith(Wall wall) {
    System.out.println("Two walls meet");
  }
}

class Demo {
  public static void main(String[] args) {
    Shape ball = new Ball();
    Shape wall = new Wall();
    ball.collideWith(wall);
  }
}
~~~~

First, runtime dispatch chooses Ball.collideWith(Shape). Inside it, the argument expression has the static type Ball, so Java selects the overload collideWith(Ball). Runtime dispatch then chooses the implementation on the actual second object, Wall. The final behavior reflects both types.

## When it helps

Use double dispatch when behavior genuinely depends on two object types and the set of types is known and controlled, for example collision rules or operations between AST nodes and visitors.

## Benefits and trade-offs

- Keeps pair-specific behavior out of one large chain of instanceof checks.
- Makes each type-pair interaction explicit.
- Adding a new type can require adding overloads throughout the hierarchy.
- The method list can grow as the product of the number of types.
- For a changing type set, pattern matching, a table of strategies, or Visitor may be easier.

**Repository source:** [double-dispatch](https://github.com/iluwatar/java-design-patterns/tree/master/double-dispatch).
