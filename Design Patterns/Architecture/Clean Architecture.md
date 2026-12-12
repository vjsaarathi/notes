---
tags:
  - design-pattern
  - java
  - architecture
  - clean-architecture
---
# Clean Architecture

## The idea

Clean Architecture puts business rules in the center and points source-code dependencies inward. The domain and use cases should not depend on databases, web frameworks, or UI toolkits. Outer layers implement interfaces that inner layers define.

## Java example

~~~~java
record Order(String id, int cents) {}
interface OrderRepository { void save(Order order); } // Core-owned boundary

final class PlaceOrder {
  private final OrderRepository orders;
  PlaceOrder(OrderRepository orders) { this.orders = orders; }

  Order execute(int cents) {
    if (cents <= 0) throw new IllegalArgumentException("Price must be positive");
    Order order = new Order(java.util.UUID.randomUUID().toString(), cents);
    orders.save(order);
    return order;
  }
}

final class InMemoryOrders implements OrderRepository {
  private final java.util.List<Order> data = new java.util.ArrayList<>();
  public void save(Order order) { data.add(order); }
}
~~~~

PlaceOrder depends on an interface it needs, not a database library. In production, a database adapter implements that interface; a test can use the in-memory adapter.

## When it helps

Use this approach when business rules must remain testable and independent from frameworks, or when infrastructure is expected to change.

## Benefits and trade-offs

- Core policy can be tested without a database or web server.
- Framework details stay at the edge of the codebase.
- Interfaces and wiring add structure; a small CRUD tool may not need all of it.
- Dependency direction is the important rule, not package names.
- Avoid creating abstractions with no boundary or likely variation.

Clean Architecture overlaps with Hexagonal and Onion Architecture; teams often use whichever vocabulary fits rather than implementing all three separately.

**Repository source:** [clean-architecture](https://github.com/iluwatar/java-design-patterns/tree/master/clean-architecture).
