---
tags:
  - design-pattern
  - java
  - messaging
  - cqrs
---
# Command Query Responsibility Segregation (CQRS)

## The idea

CQRS separates operations that change state (**commands**) from operations that read state (**queries**). The read side can be shaped for screens and reporting while the write side focuses on enforcing business rules.

CQRS does not require microservices or Event Sourcing. It can be a simple separation inside one application.

## Java example

~~~~java
record ProductView(String id, String name, int cents) {}
interface ProductQueries {
  ProductView find(String id);
}
interface ProductCommands {
  void rename(String id, String newName);
}
final class RenameProduct {
  private final ProductCommands commands;
  RenameProduct(ProductCommands commands) { this.commands = commands; }

  void execute(String id, String newName) {
    if (newName == null || newName.isBlank()) {
      throw new IllegalArgumentException("Name is required");
    }
    commands.rename(id, newName);
  }
}
~~~~

A query returns a read-optimized view. The command expresses an intent and validates it before changing state.

## When it helps

Use CQRS when read patterns differ significantly from writes, or when read scaling and projection needs are distinct.

## Benefits and trade-offs

- Read models can be shaped for fast, focused queries.
- Commands become clear business intentions.
- Separate models mean more mapping and maintenance.
- Asynchronous projections can make reads temporarily stale.
- For ordinary CRUD applications, separate query and update methods may be enough.

**Repository source:** [command-query-responsibility-segregation](https://github.com/iluwatar/java-design-patterns/tree/master/command-query-responsibility-segregation).
