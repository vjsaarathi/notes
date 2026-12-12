---
tags:
  - design-pattern
  - java
  - data-access
  - identity-map
---
# Identity Map

## The idea

Identity Map keeps a map of objects already loaded in one unit of work. Asking for the same database identity returns the same in-memory instance rather than loading a duplicate.

This matters when different parts of one transaction modify the same record: they should see the same object.

## Java example

~~~~java
import java.util.HashMap;
import java.util.Map;

record Person(long id, String name) {}
interface PersonLoader { Person load(long id); }

final class PeopleInSession {
  private final PersonLoader loader;
  private final Map<Long, Person> loaded = new HashMap<>();

  PeopleInSession(PersonLoader loader) { this.loader = loader; }

  Person get(long id) {
    return loaded.computeIfAbsent(id, loader::load);
  }
}
~~~~

The map is scoped to a session or transaction. A second call for the same ID returns the cached reference.

## When it helps

Use Identity Map inside an ORM session or a unit of work that may encounter the same entity repeatedly.

## Benefits and trade-offs

- Prevents duplicate in-memory representations of one database row.
- Can avoid repeated database reads in a session.
- Memory usage grows with the session; keep the scope short.
- Long-lived maps can serve stale data and behave like an unsafe global cache.
- Do not confuse object identity within one session with cross-process caching.

**Repository source:** [identity-map](https://github.com/iluwatar/java-design-patterns/tree/master/identity-map).
