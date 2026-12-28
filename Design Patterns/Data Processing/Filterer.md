---
tags:
  - design-pattern
  - java
  - data-processing
  - filterer
---
# Filterer

Separates a filtering criterion from the collection-processing operation, allowing reusable predicates over objects.

~~~~java
record Order(String customer,int cents,boolean paid) {}
java.util.List<Order> orders=java.util.List.of(
    new Order("Ari",12_000,true), new Order("Bo",4_000,false));
java.util.List<Order> paidLarge=orders.stream()
    .filter(Order::paid)
    .filter(o -> o.cents() >= 10_000)
    .toList();
~~~~

Useful for queries that combine reusable business criteria. Benefits: readable composition. Pitfalls: filter order affects performance; predicates should avoid hidden side effects; if queries must run in a database, translate criteria rather than loading all rows into memory.

**Repository example:** [filterer](https://github.com/iluwatar/java-design-patterns/tree/master/filterer).

## Select which items continue

A filter accepts an item and decides whether it continues through a flow. Several filters can compose a selection rule:

~~~~java
Predicate<Product> active = Product::isActive;
Predicate<Product> inStock = p -> p.quantity() > 0;
List<Product> visible = products.stream().filter(active.and(inStock)).toList();
~~~~

Use filters in search, authorization checks, event routing, and batch processing. Keep them focused and side-effect free so their order does not unexpectedly change results. Some flows need state, explanations, or asynchronous I/O; use an explicit filter interface and define whether evaluation stops at the first rejection. Avoid expensive remote calls inside predicates that might run repeatedly. Filtering decides inclusion; mapping transforms values, and validation reports errors.
