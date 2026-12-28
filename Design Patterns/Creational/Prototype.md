---
tags:
  - design-pattern
  - java
  - creational
  - prototype
---
# Prototype

## The idea

Prototype creates a new object by copying a configured example. It avoids repeating expensive or lengthy setup when many objects share a starting configuration.

## Java example: copying a level template

~~~~java
record Position(int x, int y) {}

final class Enemy {
  private final String kind;
  private final int health;
  private final Position position;

  Enemy(String kind, int health, Position position) {
    this.kind = kind;
    this.health = health;
    this.position = position;
  }

  Enemy copyAt(int x, int y) {
    // Position is immutable, so sharing this value is safe.
    return new Enemy(kind, health, new Position(x, y));
  }

  String description() {
    return kind + " with " + health + " health at " + position;
  }
}

class Demo {
  public static void main(String[] args) {
    Enemy template = new Enemy("guard", 100, new Position(0, 0));
    Enemy left = template.copyAt(10, 5);
    Enemy right = template.copyAt(30, 5);
    System.out.println(left.description());
    System.out.println(right.description());
  }
}
~~~~

The copied enemies share the template's kind and health but receive independent positions. The copy operation communicates which parts are shared and which are changed.

## When it helps

Use Prototype for preconfigured game entities, document templates, or objects whose setup is expensive and repeated.

## Benefits and trade-offs

- Reduces repeated setup code.
- Makes variations easy to create from a known-good starting point.
- Shallow copies can accidentally share mutable child objects.
- Define copy depth explicitly; Java's legacy Cloneable does not make deep-copy behavior automatic.
- If construction is cheap, a normal constructor is usually clearer.

**Repository source:** [prototype](https://github.com/iluwatar/java-design-patterns/tree/master/prototype).
