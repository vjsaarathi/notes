---
tags:
  - design-pattern
  - java
  - data-access
  - table-inheritance
---
# Table Inheritance (Class Table Inheritance)

Stores shared fields in a base table and subtype-specific fields in separate tables joined by the same key.

~~~~java
record EmployeeRow(long id,String name,String kind) {}
record EngineerDetails(long employeeId,String language) {}
record Engineer(EmployeeRow common,EngineerDetails details) {}
~~~~

A mapper loads the common employee row and then the matching subtype row. Useful when subtype-specific columns are numerous and integrity matters. Benefits: normalized schema and fewer irrelevant null fields. Pitfalls: reads require joins and writes span multiple tables, so transaction boundaries matter.

**Repository example:** [table-inheritance](https://github.com/iluwatar/java-design-patterns/tree/master/table-inheritance).

## Store subtype data in separate tables

Table Inheritance stores shared parent fields in a parent table and subtype fields in a child table. A card payment has one row in `payment` and a linked row in `card_payment`; reading the full subtype requires a join.

This keeps tables focused and supports subtype-specific constraints, avoiding the nullable columns of a single-table approach. The cost is joins and multi-table writes. Use it when subtype data is substantial and integrity matters. Enforce that child rows have a parent with a foreign key, and decide what deletion does. A deep hierarchy can make common reads expensive; choose the schema based on actual query patterns and align ORM mappings with it.
