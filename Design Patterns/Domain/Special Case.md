---
tags:
  - design-pattern
  - java
  - domain
  - special-case
---
# Special Case

Represents a missing or exceptional value as an object with normal behavior, avoiding repeated checks. This is closely related to Null Object.

~~~~java
interface Customer {
  String name();
  int discountPercent();
}
record RegularCustomer(String name) implements Customer {
  public int discountPercent(){return 0;}
}
enum UnknownCustomer implements Customer {
  INSTANCE;
  public String name(){return "Guest";}
  public int discountPercent(){return 0;}
}
~~~~

Useful for “unknown customer,” “no address,” or default configuration cases. Benefits: caller logic is simpler. Pitfalls: do not make absence indistinguishable from a real entity when it changes security, billing, or audit behavior.

**Repository example:** [special-case](https://github.com/iluwatar/java-design-patterns/tree/master/special-case).

## Replace repeated exceptional checks with an object

Special Case represents an unusual or absent situation with an object that has safe, explicit behavior. Instead of checking `customer == null` everywhere, return a `GuestCustomer` with defined permissions:

~~~~java
interface Customer { String displayName(); boolean canCheckout(); }
record RegisteredCustomer(String displayName) implements Customer {
  public boolean canCheckout() { return true; }
}
record GuestCustomer() implements Customer {
  public String displayName() { return "Guest"; }
  public boolean canCheckout() { return false; }
}
~~~~

Use this when the special case can participate in the same protocol. Do not make it pretend a required operation succeeded; a missing payment account must not return a fake receipt. Name the case clearly and preserve distinctions the caller needs. `Optional` may be more honest when absence itself should be handled explicitly.
