---
tags:
  - design-pattern
  - java
  - domain
  - value-object
---
# Value Object

## The idea

A Value Object represents a descriptive value rather than an entity with a distinct identity. Two values are equal when their meaningful data is equal. Examples include a postal address, date range, or email address.

## Java example

~~~~java
record EmailAddress(String value) {
  EmailAddress {
    if (value == null || !value.matches("[^@]+@[^@]+")) {
      throw new IllegalArgumentException("Invalid email address");
    }
  }
}

record DateRange(java.time.LocalDate start, java.time.LocalDate end) {
  DateRange {
    if (start == null || end == null || end.isBefore(start)) {
      throw new IllegalArgumentException("Invalid date range");
    }
  }

  boolean contains(java.time.LocalDate date) {
    return !date.isBefore(start) && !date.isAfter(end);
  }
}
~~~~

Records provide value-based equals and hashCode. The constructor keeps invalid instances from being created, and methods express operations meaningful to the value.

## When it helps

Use Value Objects for domain concepts defined by their attributes, especially when validation or behavior should travel with those attributes.

## Benefits and trade-offs

- Encapsulates validation and meaning in a named type.
- Value equality makes comparisons and map keys predictable.
- Prefer immutability so equality and hash codes cannot change after use.
- Avoid wrapping every primitive without adding domain meaning.
- Mutable members inside a record still need defensive copying.

An entity has identity that persists even when its fields change. A value object is identified by its contents.

**Repository source:** [value-object](https://github.com/iluwatar/java-design-patterns/tree/master/value-object).
