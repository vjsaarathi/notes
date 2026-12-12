---
tags:
  - design-pattern
  - java
  - structural
  - flyweight
---
# Flyweight

## The idea

Flyweight saves memory by sharing objects that contain repeated, reusable state. The shared part is **intrinsic state**: common and ideally immutable. Per-use details such as position or owner stay outside as **extrinsic state**.

A game may have thousands of trees but only a few tree types. The species and image are shared; each tree's location is different.

## Java example

~~~~java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;

record TreeType(String species, String imageName) {}

final class TreeTypes {
  private static final ConcurrentMap<String, TreeType> CACHE =
      new ConcurrentHashMap<>();

  static TreeType get(String species) {
    return CACHE.computeIfAbsent(
        species, name -> new TreeType(name, name + ".png"));
  }
}

record Tree(TreeType type, int x, int y) {
  void draw() {
    System.out.println(type.species() + " at " + x + "," + y);
  }
}

class Demo {
  public static void main(String[] args) {
    TreeType oak = TreeTypes.get("oak");
    Tree one = new Tree(oak, 10, 20);
    Tree two = new Tree(TreeTypes.get("oak"), 50, 30);
    System.out.println(one.type() == two.type()); // shared type object
    one.draw();
    two.draw();
  }
}
~~~~

The two Tree records share the same TreeType instance but keep different coordinates. The cache is the flyweight factory.

## When it helps

Use Flyweight when a profiler shows large numbers of objects repeat substantial immutable data, such as glyphs, map tiles, or particle definitions.

## Benefits and trade-offs

- Reduces duplicated memory for shared state.
- Centralizes creation and reuse.
- Per-instance state is split from shared state, which can make the model less intuitive.
- A cache can grow without bound if keys are unbounded.
- Do not add a cache before measuring; modern garbage-collected allocation is often inexpensive.

**Repository source:** [flyweight](https://github.com/iluwatar/java-design-patterns/tree/master/flyweight).
