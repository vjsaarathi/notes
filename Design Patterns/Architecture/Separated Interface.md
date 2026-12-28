---
tags:
  - design-pattern
  - java
  - architecture
  - separated-interface
---
# Separated Interface

Defines an interface in a package or module that does not depend on its implementation, allowing the application core to call outward through an abstraction.

~~~~java
// Application-facing contract
interface TaxCalculator { int taxCents(int subtotal); }

// Infrastructure or jurisdiction-specific implementation
final class FlatRateTax implements TaxCalculator {
  public int taxCents(int subtotal){return subtotal/10;}
}
~~~~

Useful when infrastructure is replaceable or owned by another module. Benefits: compile-time dependency points toward the abstraction. Pitfalls: interfaces without multiple implementations or a meaningful boundary add ceremony; constructor injection makes the connection explicit.

**Repository example:** [separated-interface](https://github.com/iluwatar/java-design-patterns/tree/master/separated-interface).

## Put the contract beside its consumer

Separated Interface places an abstraction in the layer that needs a capability, while the implementation lives elsewhere. The application can define a `PaymentPort`; an adapter implements it with a provider. This keeps core logic independent of vendor code:

~~~~java
interface PaymentPort { Receipt charge(Order order); }
final class Checkout {
  private final PaymentPort payments;
  Checkout(PaymentPort payments) { this.payments = payments; }
  Receipt pay(Order order) { return payments.charge(order); }
}
~~~~

Shape interfaces around what the consumer needs, not a copy of the vendor API. Too many one-method interfaces with only one permanent implementation can add ceremony; introduce a boundary when it protects change or enables useful substitution. Constructor injection makes the dependency visible and replaceable in tests.
