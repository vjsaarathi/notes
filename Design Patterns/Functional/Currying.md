---
tags:
  - design-pattern
  - java
  - functional
  - currying
---
# Currying

Transforms a function with several arguments into nested functions that each take one argument. This also enables partial application: fix one input and reuse the remaining function.

~~~~java
import java.util.function.*;
Function<Integer,Function<Integer,Integer>> add =
    a -> b -> a+b;
Function<Integer,Integer> addFive=add.apply(5);
int result=addFive.apply(3); // 8
~~~~

Useful for configuring reusable behavior and composing functions. Benefits: parameterized operations can be specialized once. Pitfalls: nested lambdas may be unfamiliar and reduce readability; use a named method when the operation is not obvious.

**Repository example:** [currying](https://github.com/iluwatar/java-design-patterns/tree/master/currying).

## Fix arguments one at a time

Currying transforms a multi-argument function into a chain of one-argument functions. Java can express it with nested `Function` values:

~~~~java
Function<Integer, Function<Integer, Integer>> add = a -> b -> a + b;
Function<Integer, Integer> addFive = add.apply(5);
System.out.println(addFive.apply(3)); // 8
~~~~

The partially applied function remembers the first argument and can be reused, for example to create a rule for one discount tier. Java's built-in function types cover common cases but may require custom interfaces for more arguments. Currying is not automatically clearer: for ordinary domain methods, a named method or configuration object is often easier to read. Avoid closures that capture mutable state.
