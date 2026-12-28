---
tags:
  - design-pattern
  - java
  - curiously-recurring-template-pattern
---
# Curiously Recurring Template Pattern (CRTP)

Uses a type parameter referring to the subclass itself to preserve fluent method return types across inheritance. Java generics can approximate this pattern.

~~~~java
abstract class Builder<T extends Builder<T>> {
  private String name;
  @SuppressWarnings("unchecked")
  T self(){return (T)this;}
  T name(String value){name=value;return self();}
}
final class UserBuilder extends Builder<UserBuilder> {
  UserBuilder admin(){return this;}
}
UserBuilder b=new UserBuilder().name("Ana").admin();
~~~~

Useful for fluent builders and self-typed APIs. Benefits: subclass-specific methods remain available after base methods. Pitfalls: unchecked casts and complex generic signatures; Java has no C++ templates, so keep the pattern small and documented.

**Repository example:** [curiously-recurring-template-pattern](https://github.com/iluwatar/java-design-patterns/tree/master/curiously-recurring-template-pattern).

## Preserve subtype methods in a fluent API

Java lacks a direct self type for base-class methods. CRTP uses a generic type parameter that a subclass supplies as itself:

~~~~java
abstract class Builder<T extends Builder<T>> {
  protected abstract T self();
  T named(String name) { setName(name); return self(); }
  abstract void setName(String name);
}
final class UserBuilder extends Builder<UserBuilder> {
  private String name;
  protected UserBuilder self() { return this; }
  void setName(String n) { name = n; }
  UserBuilder admin() { return this; }
}
~~~~

Now a call to `named` still has type `UserBuilder`, so subtype methods remain available. This is useful for fluent builder hierarchies and typed APIs. It is advanced and errors can be confusing; prefer a concrete builder or composition when there are few subclasses. The generic bound affects compile-time types but does not enforce runtime invariants.
