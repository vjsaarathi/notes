---
tags:
  - design-pattern
  - java
  - behavioral
  - interpreter
---
# Interpreter

Represents grammar rules as objects and evaluates expressions in that small language.

~~~~java
interface Expr { boolean eval(int value); }
record GreaterThan(int limit) implements Expr {
  public boolean eval(int value){return value>limit;}
}
record And(Expr left,Expr right) implements Expr {
  public boolean eval(int value){return left.eval(value)&&right.eval(value);}
}
Expr rule=new And(new GreaterThan(10),new GreaterThan(20));
boolean accepted=rule.eval(25);
~~~~

Useful for small rule languages, filters, and arithmetic expressions. Benefits: grammar is visible and composable. Pitfalls: one class per rule can multiply quickly; parsing, precedence, and errors are hard. Use a parser library for a real language.

**Repository example:** [interpreter](https://github.com/iluwatar/java-design-patterns/tree/master/interpreter).

## Represent a small language as objects

Interpreter models a language's grammar with expression types. Each expression evaluates itself in a context. A tiny rule language might support equality and conjunction:

~~~~java
interface Expr { boolean eval(Map<String, Object> row); }
record Equals(String field, Object value) implements Expr {
  public boolean eval(Map<String,Object> row) { return value.equals(row.get(field)); }
}
record And(Expr left, Expr right) implements Expr {
  public boolean eval(Map<String,Object> row) { return left.eval(row) && right.eval(row); }
}
~~~~

Use it for small filters, configuration expressions, or embedded rules with a limited grammar. As the grammar grows, add a parser and syntax tree or use an established expression library. Validate input and restrict operations; never turn user text into arbitrary Java code. Interpreter makes new expression types easy to add, but adding a new operation across every expression can be awkward. For a large language, parser tooling is safer and easier to maintain.
