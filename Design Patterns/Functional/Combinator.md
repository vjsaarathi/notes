---
tags:
  - design-pattern
  - java
  - functional
  - combinator
---
# Combinator

Builds complex behavior by combining small functions or predicates. In Java, functional interfaces and default methods make this composition readable.

~~~~java
import java.util.function.Predicate;
record User(String email,boolean active) {}
Predicate<User> active = User::active;
Predicate<User> hasEmail = u -> u.email()!=null && u.email().contains("@");
Predicate<User> canNotify = active.and(hasEmail);
boolean send = canNotify.test(new User("a@example.test",true));
~~~~

Useful for validation policies and reusable filters. Benefits: small rules can be tested and recombined. Pitfalls: long chains obscure behavior and evaluation order; name meaningful combinations instead of building one enormous lambda.

**Repository example:** [combinator](https://github.com/iluwatar/java-design-patterns/tree/master/combinator).

## Combine small behaviors into one

A combinator is a function that accepts functions and returns a new function. For example, combine predicates with logical AND:

~~~~java
static <T> Predicate<T> both(Predicate<T> a, Predicate<T> b) {
  return value -> a.test(value) && b.test(value);
}
Predicate<User> valid = both(User::hasName, User::hasEmail);
~~~~

This lets small policies be assembled instead of placed in a large inheritance tree. Use combinators for validation, routing, and transformations. Name composed behavior and avoid deeply nested lambdas. Evaluation order matters: `&&` short-circuits, so the second predicate may not run. If composition needs state, diagnostics, or many options, a named class is clearer than a generic helper.
