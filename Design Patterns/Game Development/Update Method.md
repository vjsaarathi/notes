---
tags:
  - design-pattern
  - java
  - game-development
  - update-method
---
# Update Method

Gives each game object or simulation participant one update step per frame. The main loop calls every object's update with elapsed time.

~~~~java
interface Updatable { void update(double deltaSeconds); }
final class Mover implements Updatable {
  private double x;
  public void update(double dt){x+=10*dt;}
  double x(){return x;}
}
final class World {
  private final java.util.List<Updatable> objects=new java.util.ArrayList<>();
  void add(Updatable item){objects.add(item);}
  void update(double dt){for(var item:java.util.List.copyOf(objects)) item.update(dt);}
}
~~~~

Useful for games and simulations with many independent behaviors. Benefits: components share one predictable tick. Pitfalls: frame rate differences affect behavior unless time-based; adding/removing during update needs a policy; long updates cause frame drops.

**Repository example:** [update-method](https://github.com/iluwatar/java-design-patterns/tree/master/update-method).

## Give each entity one time-step operation

Update Method gives each entity an `update` operation that advances its state for a frame or elapsed interval. The game loop can call every entity without knowing its concrete behavior:

~~~~java
interface Updatable { void update(double seconds); }
for (Updatable entity : entities) entity.update(deltaSeconds);
~~~~

A player updates movement, a particle reduces its lifetime, and an enemy chooses an action. This keeps behavior near each entity and the main loop generic. Pass elapsed or fixed time explicitly rather than reading a global clock. Collect additions/removals during iteration and apply them safely afterward. Update order can affect results, so define ordering when entities interact. Too many tiny objects can add dispatch overhead; measure before optimizing.
