---
tags:
  - design-pattern
  - java
  - architecture
  - monolithic-architecture
---
# Monolithic Architecture

## The idea

A monolith is an application built and deployed as one unit. It can still have well-separated modules, layers, and domain boundaries. “Monolithic” describes deployment shape; it does not require tangled code.

## Java example

~~~~java
final class Shop {
  private final Catalog catalog;
  private final Orders orders;
  private final Payments payments;

  Shop(Catalog catalog, Orders orders, Payments payments) {
    this.catalog = catalog;
    this.orders = orders;
    this.payments = payments;
  }

  void purchase(String sku, String customerId) {
    Product product = catalog.require(sku);
    Order order = orders.create(product, customerId);
    payments.charge(order);
  }
}
~~~~

These modules can live in one codebase and process while still having explicit interfaces. A monolith can use one database transaction across modules more easily than separately deployed services.

## When it helps

Use a monolith for a cohesive product, especially when the team is small or the domain is still changing. It is often simpler to build, test, deploy, and debug than a distributed system.

## Benefits and trade-offs

- Local calls and transactions are straightforward.
- One deployment artifact can be simpler to operate.
- A poorly modularized monolith can become tightly coupled.
- Scaling one hot function may require scaling the whole application.
- Split into services when team ownership, deployment independence, or measured scaling needs justify the distributed-system cost.

Start with internal module boundaries so future separation remains possible.

**Repository source:** [monolithic-architecture](https://github.com/iluwatar/java-design-patterns/tree/master/monolithic-architecture).
