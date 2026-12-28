---
tags:
  - design-pattern
  - java
  - creational
  - step-builder
---
# Step Builder

## The idea

Step Builder is a Builder variation where each builder interface exposes only the next valid step. It can make required fields and construction order visible to the Java compiler.

## Java example: requiring a name before an email

~~~~java
record Person(String name, String email, int age) {}

interface NeedName {
  NeedEmail name(String name);
}
interface NeedEmail {
  OptionalSteps email(String email);
}
interface OptionalSteps {
  OptionalSteps age(int age);
  Person build();
}

final class PersonBuilder implements NeedName, NeedEmail, OptionalSteps {
  private String name;
  private String email;
  private int age = 0;

  public NeedEmail name(String name) {
    this.name = name;
    return this;
  }

  public OptionalSteps email(String email) {
    this.email = email;
    return this;
  }

  public OptionalSteps age(int age) {
    this.age = age;
    return this;
  }

  public Person build() {
    return new Person(name, email, age);
  }
}

class Demo {
  public static void main(String[] args) {
    Person person = new PersonBuilder()
        .name("Ari")
        .email("ari@example.test")
        .age(28)
        .build();
  }
}
~~~~

A caller cannot call email before name because the NeedName interface does not provide that method. Once required steps are complete, OptionalSteps exposes optional configuration and build.

## When it helps

Use Step Builder when an object has mandatory values with an important order, and preventing incomplete construction at compile time is valuable.

## Benefits and trade-offs

- Required steps become part of the type-safe API.
- The call sequence documents how to construct a valid object.
- Each step often needs another interface, making the builder verbose.
- Optional fields and many alternative paths can make the interface maze confusing.
- A regular Builder with validation is simpler for most objects.

**Repository source:** [step-builder](https://github.com/iluwatar/java-design-patterns/tree/master/step-builder).
