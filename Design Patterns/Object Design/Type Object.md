---
tags:
  - design-pattern
  - java
  - object-design
  - type-object
---
# Type Object

## The idea

Type Object represents configurable kinds as data objects instead of making a subclass for every kind. Individual instances refer to a shared type definition.

A game with Warrior, Mage, and Archer characters could create one class per kind. If players can define new kinds, a Type Object stores the changeable attributes as data.

## Java example

~~~~java
record CharacterType(String name, int health, int damage) {}
record Character(CharacterType type, int level) {
  int attackDamage() { return type.damage() * level; }
  String description() { return type.name() + " level " + level; }
}
class Demo {
  public static void main(String[] args) {
    CharacterType mage = new CharacterType("Mage", 20, 8);
    Character first = new Character(mage, 1);
    Character veteran = new Character(mage, 5);
    System.out.println(veteran.attackDamage());
  }
}
~~~~

Both characters share the Mage definition but have separate levels. A new configured type can be added as data without writing another subclass.

## When it helps

Use Type Object for user-configurable product kinds, game unit definitions, or categories whose attributes change independently from instance state.

## Benefits and trade-offs

- New types can be added as data rather than code.
- Instances share common configuration.
- Type data needs validation, versioning, and clear ownership.
- If behavior differs substantially, a pile of type flags can become a hidden conditional system.
- Keep invariant behavior in code unless users truly need to define behavior dynamically.

**Repository source:** [type-object](https://github.com/iluwatar/java-design-patterns/tree/master/type-object).
