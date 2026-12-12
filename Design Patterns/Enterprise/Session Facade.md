---
tags:
  - design-pattern
  - java
  - enterprise
  - session-facade
---
# Session Facade

Provides a coarse-grained interface to several business operations, reducing the number of calls and hiding subsystem coordination from a client.

~~~~java
interface Inventory { boolean reserve(String sku); }
interface Billing { void charge(String orderId); }
interface Shipping { void ship(String orderId); }
final class OrderFacade {
  private final Inventory inventory; private final Billing billing; private final Shipping shipping;
  OrderFacade(Inventory i,Billing b,Shipping s){inventory=i;billing=b;shipping=s;}
  void place(String order,String sku) {
    if(!inventory.reserve(sku)) throw new IllegalStateException("unavailable");
    billing.charge(order);
    shipping.ship(order);
  }
}
~~~~

Useful for remote enterprise APIs and use-case boundaries. Benefits: fewer client calls and encapsulated workflow. Pitfalls: failures between steps need transaction or compensation; keep facade cohesive and avoid embedding every business rule into one object.

**Repository example:** [session-facade](https://github.com/iluwatar/java-design-patterns/tree/master/session-facade).

## One operation for a multi-step workflow

A Session Facade offers a simple entry point to a multi-step business workflow. A client calls `checkout(cartId)` instead of separately validating a cart, reserving stock, charging a card, and creating a shipment. The facade coordinates operations and returns a client-friendly result:

~~~~java
final class CheckoutFacade {
  private final CartService carts; private final PaymentService payments;
  CheckoutFacade(CartService c, PaymentService p) { carts=c; payments=p; }
  Receipt checkout(String id) {
    Cart cart = carts.validate(id);
    return payments.charge(cart.totalCents());
  }
}
~~~~

Use it at a service or remote boundary to reduce chatty calls. Keep it as orchestration; domain invariants belong in domain services. Multi-step transactions need rollback or compensation behavior. Avoid turning the facade into the only place business logic lives or exposing one generic method with dozens of flags.
