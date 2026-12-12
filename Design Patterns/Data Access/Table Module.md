---
tags:
  - design-pattern
  - java
  - data-access
  - table-module
---
# Table Module

## The idea

Table Module organizes data and business operations around one database table or record set. Unlike a Domain Model, it is not one rich object per row; one module handles operations for all rows of a table.

## Java example

~~~~java
record CustomerRow(long id, String name, boolean active) {}

final class Customers {
  private final java.util.Map<Long, CustomerRow> rows = new java.util.HashMap<>();

  CustomerRow find(long id) { return rows.get(id); }

  void add(CustomerRow customer) {
    if (rows.containsKey(customer.id())) throw new IllegalArgumentException("Duplicate");
    rows.put(customer.id(), customer);
  }

  void deactivate(long id) {
    CustomerRow current = rows.get(id);
    if (current != null) {
      rows.put(id, new CustomerRow(id, current.name(), false));
    }
  }
}
~~~~

The module performs operations over the set rather than giving every row a rich object with its own behavior.

## When it helps

Use Table Module in data-centric applications with straightforward table-oriented rules, especially when working with tabular records or generated data layers.

## Benefits and trade-offs

- Centralizes behavior for one record set.
- Fits naturally with table-oriented systems and reports.
- Rich relationships between records can become awkward.
- A module may accumulate unrelated methods as one table gains responsibilities.
- If domain invariants span several objects, an aggregate-oriented Domain Model may be a better fit.

**Repository source:** [table-module](https://github.com/iluwatar/java-design-patterns/tree/master/table-module).
