---
tags:
  - design-pattern
  - java
  - architecture
  - onion-architecture
---
# Onion Architecture

## The idea

Onion Architecture organizes the system in concentric layers around the domain. Dependencies point toward the center: infrastructure depends on application and domain code, while domain rules do not depend on databases, web servers, or UI.

## Java example

~~~~java
record Person(String name) {
  Person {
    if (name == null || name.isBlank()) throw new IllegalArgumentException();
  }
}
interface PersonRepository { void save(Person person); } // Inner contract

final class SavePerson {
  private final PersonRepository people;
  SavePerson(PersonRepository people) { this.people = people; }
  void execute(String name) { people.save(new Person(name)); }
}

final class MemoryPeople implements PersonRepository {
  private final java.util.List<Person> data = new java.util.ArrayList<>();
  public void save(Person person) { data.add(person); }
}
~~~~

The use case and domain type compile without any persistence framework. MemoryPeople is an outer adapter that implements a contract the application needs.

## When it helps

Use it for domains with meaningful rules where infrastructure should be replaceable and the core should be tested independently.

## Benefits and trade-offs

- Keeps domain rules independent from external libraries.
- Makes dependency direction easier to review.
- Similar to Hexagonal and Clean Architecture; do not combine all their abstractions without a reason.
- Too many abstractions can overwhelm small applications.
- Put an interface where it protects an inward dependency, not automatically beside every class.

**Repository source:** [onion-architecture](https://github.com/iluwatar/java-design-patterns/tree/master/onion-architecture).
