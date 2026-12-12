---
tags:
  - design-pattern
  - java
  - testing
  - object-mother
---
# Object Mother

## The idea

Object Mother centralizes the creation of common test objects in meaningful, ready-to-use states. It is a test-data pattern, not a production object-creation pattern.

## Java example

~~~~java
record Customer(String id, String name, boolean premium) {}
final class TestCustomers {
  private TestCustomers() {}
  static Customer regular() {
    return new Customer("customer-1", "Ari", false);
  }
  static Customer premium() {
    return new Customer("customer-2", "Bo", true);
  }
}
~~~~

A test can ask for a premium customer without repeating every field:

~~~~java
@Test
void premiumCustomerGetsDiscount() {
  Customer customer = TestCustomers.premium();
  assertEquals(10, pricing.discountPercent(customer));
}
~~~~

The factory method name tells readers which state matters to the test. If a test depends on a specific email or ID, let it override that value with a builder or local fixture.

## When it helps

Use Object Mother when many tests repeatedly need a small set of canonical domain objects.

## Benefits and trade-offs

- Removes repetitive fixture setup.
- Gives tests meaningful names for common scenarios.
- A central mother can grow into a hard-to-maintain test-data god object.
- Hidden defaults can make a test depend on fields it never mentions.
- Prefer local fixture builders for highly customized cases.

**Repository source:** [object-mother](https://github.com/iluwatar/java-design-patterns/tree/master/object-mother).
