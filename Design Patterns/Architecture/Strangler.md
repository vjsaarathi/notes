---
tags:
  - design-pattern
  - java
  - architecture
  - strangler
---
# Strangler

## The idea

Strangler replaces a legacy system gradually. A routing boundary sends some capabilities to a new implementation while the old system continues to serve the rest. As more functionality moves, the old system shrinks until it can be retired.

## Java example: route migrated customer IDs

~~~~java
import java.util.Set;

interface CustomerNames {
  String name(String id);
}
final class RoutingCustomerNames implements CustomerNames {
  private final CustomerNames legacy;
  private final CustomerNames modern;
  private final Set<String> migratedIds;

  RoutingCustomerNames(CustomerNames legacy, CustomerNames modern, Set<String> ids) {
    this.legacy = legacy;
    this.modern = modern;
    this.migratedIds = Set.copyOf(ids);
  }

  public String name(String id) {
    return migratedIds.contains(id) ? modern.name(id) : legacy.name(id);
  }
}
~~~~

The routing rule is one small piece. A real migration must also handle writes, data synchronization, observability, and rollback.

## When it helps

Use Strangler when replacing a system that cannot be stopped for a “big bang” rewrite and capabilities can be moved incrementally.

## Benefits and trade-offs

- Users can continue using the old system during migration.
- Each migrated capability can be checked and rolled back separately.
- Old and new systems may hold inconsistent copies of data.
- The routing boundary can accidentally become permanent.
- Define ownership of reads and writes for every migrated capability and schedule removal of the old path.

**Repository source:** [strangler](https://github.com/iluwatar/java-design-patterns/tree/master/strangler).
