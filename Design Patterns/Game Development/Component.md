---
tags:
  - design-pattern
  - java
  - game-development
  - component
---
# Component

## The idea

Component composes an entity from small capabilities rather than building a deep class hierarchy. A game character can have movement, rendering, health, and sound components; another entity can reuse only some of them.

## Java example

~~~~java
interface Updatable {
  void update(double elapsedSeconds);
}
final class Position {
  double x;
  double y;
}
final class MoveComponent implements Updatable {
  private final Position position;
  private final double speed;
  MoveComponent(Position position, double speed) {
    this.position = position;
    this.speed = speed;
  }
  public void update(double seconds) {
    position.x += speed * seconds;
  }
}
final class GameEntity {
  private final java.util.List<Updatable> updates = new java.util.ArrayList<>();
  void add(Updatable component) { updates.add(component); }
  void update(double seconds) {
    for (Updatable component : java.util.List.copyOf(updates)) {
      component.update(seconds);
    }
  }
}
~~~~

An entity contains capabilities and delegates each update. A different entity can use a different set of components without needing a new subclass for every combination.

## When it helps

Use Component for game entities, simulation objects, or configurable systems with many combinations of behavior.

## Benefits and trade-offs

- Capabilities can be reused and combined.
- Avoids subclass combinations such as FlyingArmoredPlayer or SwimmingArmoredPlayer.
- Components may need coordination and ordering rules.
- A generic entity that stores every component by raw type can become hard to understand.
- Keep component ownership and lifecycle explicit.

**Repository source:** [component](https://github.com/iluwatar/java-design-patterns/tree/master/component).
