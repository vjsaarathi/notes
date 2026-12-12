---
tags:
  - design-pattern
  - java
  - functional
  - monad
---
# Monad

A type that wraps a value or computation and provides a way to chain the next operation while preserving the wrapper's context. Java Optional and CompletableFuture offer familiar examples of this idea.

~~~~java
import java.util.Optional;
record User(String email) {}
Optional<User> user=Optional.of(new User("a@example.test"));
Optional<String> email=user.map(User::email);
Optional<String> domain=email
    .filter(s -> s.contains("@"))
    .map(s -> s.substring(s.indexOf('@')+1));
~~~~

Here Optional carries the possibility of absence through the chain. Use it to avoid nested null checks for a single optional value. Benefits: explicit context and composable transformations. Pitfalls: Optional is not meant for every field or collection; do not call get without checking, and avoid wrapping already asynchronous work in ad hoc custom monads.

**Repository example:** [monad](https://github.com/iluwatar/java-design-patterns/tree/master/monad).

## Sequence computations that carry context

A monad is a general way to sequence computations where each step carries context such as possible absence, failure, asynchronous completion, or multiple choices. In everyday Java, `Optional.flatMap` is familiar: each step may return another optional without creating nested containers:

~~~~java
Optional<User> user = findUser(id);
Optional<Address> address = user.flatMap(User::primaryAddress);
~~~~

`flatMap` applies a function that already returns an Optional and flattens the result. Use library APIs such as `Optional`, `Stream`, and `CompletableFuture`; implementing a generic monad is rarely necessary. Do not use Optional to hide why a required value is missing or automatically wrap every nullable field. The abstract term matters less than knowing each container's rules for sequencing and failure.
