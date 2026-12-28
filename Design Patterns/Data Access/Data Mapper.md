---
tags:
  - design-pattern
  - java
  - data-access
  - data-mapper
---
# Data Mapper

## The idea

Data Mapper translates between database-shaped data and domain objects while keeping those models independent. The domain object does not need to know the SQL schema, and the database row does not need to contain domain behavior.

## Java example

~~~~java
record CustomerRow(long customer_id, String display_name) {}
record Customer(long id, String name) {}

final class CustomerMapper {
  Customer toDomain(CustomerRow row) {
    return new Customer(row.customer_id(), row.display_name());
  }

  CustomerRow toRow(Customer customer) {
    return new CustomerRow(customer.id(), customer.name());
  }
}
~~~~

A DAO or Repository can use this mapper when converting query results or preparing writes. The mapping rules are explicit and can be tested separately.

## When it helps

Use Data Mapper when the relational schema differs from the domain model, when one domain object combines several rows, or when persistence annotations would couple core code to an ORM.

## Benefits and trade-offs

- Domain and storage models can evolve independently.
- Mapping logic has one testable home.
- Relationships and partial updates can make mapping code grow.
- Null, enum, timezone, and default-value handling must be explicit.
- For a tiny table and simple record, a separate mapper may add little value.

**Repository source:** [data-mapper](https://github.com/iluwatar/java-design-patterns/tree/master/data-mapper).
