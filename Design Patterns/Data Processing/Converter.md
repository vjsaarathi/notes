---
tags:
  - design-pattern
  - java
  - data-processing
  - converter
---
# Converter

Provides a reusable conversion between corresponding types, keeping source and target types independent.

~~~~java
import java.util.function.Function;
record UserRow(long id,String displayName) {}
record User(long id,String name) {}
Function<UserRow,User> toDomain=row -> new User(row.id(),row.displayName());
Function<User,UserRow> toRow=user -> new UserRow(user.id(),user.name());
~~~~

Useful at API, database, and domain boundaries. Benefits: conversion rules are centralized and testable. Pitfalls: bidirectional conversions may not be lossless; define how missing fields, defaults, and invalid values are handled rather than assuming symmetry.

**Repository example:** [converter](https://github.com/iluwatar/java-design-patterns/tree/master/converter).

## Translate between representations

A Converter transforms one representation to another, such as an API request to a domain command or a database row to a domain object. Put field mapping in one named place:

~~~~java
record UserRow(long id, String name) {}
record User(long id, String displayName) {}
final class UserConverter {
  User toDomain(UserRow row) { return new User(row.id(), row.name().trim()); }
}
~~~~

Use converters at boundaries where representations have different meanings or constraints. Make normalization and validation deliberate; silently dropping fields or inventing defaults can corrupt data. Define behavior for nulls and invalid collection elements. Generated mappers reduce repetition but still need tests for important mappings. Keep conversion free of database access and workflow orchestration so it remains predictable.
