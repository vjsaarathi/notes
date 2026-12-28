---
tags:
  - design-pattern
  - java
  - object-design
  - role-object
---
# Role Object

## The idea

Role Object lets one entity hold different roles that add behavior or responsibility at runtime. It avoids creating a subclass for every combination of roles.

For example, an employee may be a cashier during one shift and a stock clerk during another.

## Java example

~~~~java
interface Role {
  String performTask();
}
record CashierRole(String register) implements Role {
  public String performTask() { return "serves at register " + register; }
}
record StockRole(String aisle) implements Role {
  public String performTask() { return "stocks aisle " + aisle; }
}
final class Employee {
  private final java.util.List<Role> roles = new java.util.ArrayList<>();
  void addRole(Role role) { roles.add(role); }
  java.util.List<String> tasks() {
    return roles.stream().map(Role::performTask).toList();
  }
}
class Demo {
  public static void main(String[] args) {
    Employee worker = new Employee();
    worker.addRole(new CashierRole("2"));
    worker.addRole(new StockRole("produce"));
    worker.tasks().forEach(System.out::println);
  }
}
~~~~

Employee stays one type while its current roles vary. Each role owns its behavior and can be independently composed.

## When it helps

Use it when roles are dynamic and can be combined, such as user capabilities, game characters, or employees with changing responsibilities.

## Benefits and trade-offs

- Avoids a large subclass tree for role combinations.
- Roles can be added or removed at runtime.
- Role identity, lifecycle, and conflicting permissions need explicit rules.
- An untyped role map can hide what an entity can do.
- Do not use roles to bypass authorization checks; permissions need their own explicit policy.

**Repository source:** [role-object](https://github.com/iluwatar/java-design-patterns/tree/master/role-object).
