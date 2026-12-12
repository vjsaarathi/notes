---
tags:
  - design-pattern
  - java
  - api-design
  - fluent-interface
---
# Fluent Interface

## The idea

A Fluent Interface makes an API read as a sequence of meaningful operations, commonly by returning the same object (or the next step) from each method. Chaining is a style of API design; Builder is one common use of it.

## Java example: building a readable query

~~~~java
final class Query {
  private String table;
  private String condition;

  Query from(String table) {
    this.table = table;
    return this;
  }

  Query where(String condition) {
    this.condition = condition;
    return this;
  }

  String build() {
    if (table == null) throw new IllegalStateException("Choose a table");
    return "SELECT * FROM " + table
        + (condition == null ? "" : " WHERE " + condition);
  }
}

class Demo {
  public static void main(String[] args) {
    String query = new Query()
        .from("books")
        .where("available = true")
        .build();
    System.out.println(query);
  }
}
~~~~

The chain reads in the same order as the query. The example is for API illustration; real SQL should use prepared statements rather than concatenate user input.

## When it helps

Use fluent methods for builders, query DSLs, test setup, and APIs where steps naturally form a readable sentence.

## Benefits and trade-offs

- Call sites can communicate intent clearly.
- Related options are grouped into one expression.
- Mutable chained objects can be reused in a surprising state.
- Very long chains become difficult to debug; break them into named intermediate values.
- Use staged interfaces if method order must be enforced.

Fluency is about readability, not minimizing line count. A clear multi-line chain is often easier to read than one compressed line.

**Repository source:** [fluent-interface](https://github.com/iluwatar/java-design-patterns/tree/master/fluent-interface).
