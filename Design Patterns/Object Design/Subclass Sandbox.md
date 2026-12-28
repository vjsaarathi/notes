---
tags:
  - design-pattern
  - java
  - object-design
  - subclass-sandbox
---
# Subclass Sandbox

A base class defines a safe algorithm and exposes a small set of protected hooks for subclasses to customize. It limits what subclasses can alter.

~~~~java
abstract class Character {
  public final void takeTurn() {
    chooseAction();
    applyRules();
  }
  protected abstract void chooseAction();
  private void applyRules(){System.out.println("common rules applied");}
}
final class Guard extends Character {
  protected void chooseAction(){System.out.println("guard patrols");}
}
~~~~

Useful in game behavior frameworks and controlled extension points. Benefits: shared invariants remain in base code. Pitfalls: inheritance still couples subclasses to internal design; avoid exposing too many hooks and prefer composition when behaviors vary independently.

**Repository example:** [subclass-sandbox](https://github.com/iluwatar/java-design-patterns/tree/master/subclass-sandbox).

## Keep the algorithm fixed and customize hooks

Subclass Sandbox puts a reusable algorithm in a base class and allows subclasses to customize protected operations without rewriting the overall sequence:

~~~~java
abstract class GameCharacter {
  final void update() { move(); chooseAction(); }
  protected abstract void move();
  protected abstract void chooseAction();
}
~~~~

Use it when the sequence must remain consistent but selected steps vary. Keep hooks narrow and document their contract. Too many protected methods expose internals and make base-class changes risky; powerful hooks can let subclasses break invariants. Mark the template method final when subclasses must not reorder required steps. If variations are interchangeable policies, composition with Strategy is often easier to test and combine.
