---
tags:
  - design-pattern
  - java
  - domain
  - specification
---
# Specification

## The idea

Specification packages a business rule into a named object that can be tested and combined with other rules. Rules such as “adult” and “verified” can be combined to describe a larger decision.

## Java example

~~~~java
import java.util.function.Predicate;

record Applicant(int age, boolean verified, int incomeCents) {}

interface Specification<T> extends Predicate<T> {
  default Specification<T> andSpec(Specification<T> other) {
    return value -> test(value) && other.test(value);
  }

  default Specification<T> orSpec(Specification<T> other) {
    return value -> test(value) || other.test(value);
  }
}

class Demo {
  public static void main(String[] args) {
    Specification<Applicant> adult = a -> a.age() >= 18;
    Specification<Applicant> verified = Applicant::verified;
    Specification<Applicant> eligible = adult.andSpec(verified);

    System.out.println(eligible.test(new Applicant(25, true, 50_000)));
  }
}
~~~~

The rules can be tested individually and named for domain meaning. Short-circuit behavior is preserved: the second rule is not checked if the first is false for andSpec.

## When it helps

Use Specification for reusable eligibility rules, filters, policy checks, or search criteria that combine with AND/OR logic.

## Benefits and trade-offs

- Rules become named, reusable, and independently testable.
- Different combinations can be assembled without editing the domain object.
- Too much composition can obscure the final decision.
- If filtering data in a database, translate specifications into queries rather than loading every row first.
- For one simple condition, a named method or if statement is simpler.

**Repository source:** [specification](https://github.com/iluwatar/java-design-patterns/tree/master/specification).
