---
tags:
  - design-pattern
  - java
  - object-design
  - twin
---
# Twin

## The idea

Twin models one conceptual entity with two cooperating objects, each serving a different class hierarchy or responsibility. Java has single class inheritance, so two objects can play complementary roles and refer to each other.

This is uncommon in everyday application code; simple composition is often enough.

## Java example: visual sprite and physics body

~~~~java
final class Sprite {
  private int x;
  private int y;
  void moveTo(int x, int y) { this.x = x; this.y = y; }
  String position() { return x + "," + y; }
}
final class PhysicsBody {
  private final Sprite sprite;
  private double velocityX;
  PhysicsBody(Sprite sprite) { this.sprite = sprite; }
  void applyForce(double force) { velocityX += force; }
  void step() {
    int nextX = (int) (velocityX);
    sprite.moveTo(nextX, 0);
  }
}
class Demo {
  public static void main(String[] args) {
    Sprite sprite = new Sprite();
    PhysicsBody body = new PhysicsBody(sprite);
    body.applyForce(3);
    body.step();
    System.out.println(sprite.position());
  }
}
~~~~

The sprite owns visual state; the physics body owns motion state and updates the sprite. A fuller design may have a shared identifier and an explicit lifecycle manager to create and dispose of the pair together.

## When it helps

Use Twin only when one logical entity must participate in two frameworks or hierarchies that cannot share a common superclass.

## Benefits and trade-offs

- Lets each object fit its own inheritance or API constraints.
- Keeps distinct responsibilities separate.
- The pair can become inconsistent if one object changes without the other.
- Creation, identity, and disposal must be coordinated.
- Prefer one object with composed components unless two collaborating identities solve a real constraint.

**Repository source:** [twin](https://github.com/iluwatar/java-design-patterns/tree/master/twin).
