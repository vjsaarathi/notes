---
tags:
  - design-pattern
  - java
  - testing
  - arrange-act-assert
---
# Arrange-Act-Assert (AAA)

Structures a test into setup, one action, and verification. It is a testing habit that makes examples easier to read and failures easier to locate.

~~~~java
@Test
void addsItemsToCart() {
  // Arrange
  Cart cart=new Cart();
  // Act
  cart.add("book");
  // Assert
  assertEquals(1,cart.itemCount());
}
~~~~

Use it for focused unit tests. Benefits: consistent test shape. Pitfalls: tests can still be coupled to implementation; keep one behavior per test and avoid excessive setup. AAA is a readability convention, not a substitute for good test design.

**Repository example:** [arrange-act-assert](https://github.com/iluwatar/java-design-patterns/tree/master/arrange-act-assert).

## Make the behavior visible

Arrange-Act-Assert separates a test into setup, behavior, and expected outcome:

~~~~java
@Test void appliesTenPercentMemberDiscount() {
  // Arrange
  Order order = new Order(1_000, true);
  DiscountService service = new DiscountService();
  // Act
  int total = service.totalAfterDiscount(order);
  // Assert
  assertEquals(900, total);
}
~~~~

This structure makes intent visible and helps diagnose failures. Arrange only what the test needs, perform one meaningful action, and assert observable behavior rather than private implementation. Several assertions are fine when they describe one outcome; unrelated acts often deserve separate tests. Keep helpers from hiding important setup facts. AAA is a test-writing convention, not runtime architecture, and it works alongside descriptive names and edge-case coverage.
