---
tags:
  - design-pattern
  - java
  - behavioral
  - strategy
---
# Strategy

## The idea

Strategy puts interchangeable algorithms behind one interface. The caller uses the same operation while choosing which algorithm to apply. The algorithm can be selected through configuration, user choice, or the type of request.

## Java example: shipping cost choices

~~~~java
interface ShippingStrategy {
  int costCents(int distanceKm);
}

final class StandardShipping implements ShippingStrategy {
  public int costCents(int km) { return 500 + km * 10; }
}

final class ExpressShipping implements ShippingStrategy {
  public int costCents(int km) { return 1200 + km * 20; }
}

final class Checkout {
  private final ShippingStrategy shipping;
  Checkout(ShippingStrategy shipping) { this.shipping = shipping; }
  int shippingCost(int distanceKm) { return shipping.costCents(distanceKm); }
}

class Demo {
  public static void main(String[] args) {
    Checkout order = new Checkout(new ExpressShipping());
    System.out.println(order.shippingCost(10));
  }
}
~~~~

Checkout depends on the strategy interface, so a new shipping algorithm can be added without rewriting Checkout. In a real system, select the strategy from validated configuration or the order context.

## When it helps

Use Strategy for pricing rules, sorting, compression, route selection, authentication policies, or any behavior with several meaningful algorithms.

## Benefits and trade-offs

- Algorithms are separate and independently testable.
- Add a strategy without editing the class that uses it.
- The caller needs a clear place to select the strategy.
- A class per trivial one-line branch can be more complex than a conditional.
- Do not let the strategies disagree about hidden assumptions such as currency units or input validation.

Strategy swaps an algorithm. State models lifecycle-dependent behavior and often controls its own transitions.

**Repository source:** [strategy](https://github.com/iluwatar/java-design-patterns/tree/master/strategy).
