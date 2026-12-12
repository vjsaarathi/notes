---
tags:
  - design-pattern
  - java
  - private-class-data
---
# Private Class Data

Moves sensitive or immutable fields into a private holder so callers cannot mutate or depend on internal state.

~~~~java
final class PaymentCard {
  private final Details details;
  private static final class Details {
    final String lastFour;
    final String token;
    Details(String lastFour,String token){this.lastFour=lastFour;this.token=token;}
  }
  PaymentCard(String lastFour,String token){details=new Details(lastFour,token);}
  String display(){return "**** "+details.lastFour;}
}
~~~~

Useful for encapsulation and protecting invariants. Benefits: controlled access and reduced accidental coupling. Pitfalls: nested data wrappers can add complexity without real protection; Java access modifiers and immutable value objects may be enough.

**Repository example:** [private-class-data](https://github.com/iluwatar/java-design-patterns/tree/master/private-class-data).

## Protect state after construction

Private Class Data moves a class's state into a private holder and exposes only needed operations. The holder can be immutable, preventing accidental change to configuration:

~~~~java
final class Report {
  private record Data(String title, List<String> rows) {}
  private final Data data;
  Report(String title, List<String> rows) {
    data = new Data(title, List.copyOf(rows));
  }
  String title() { return data.title(); }
}
~~~~

This can make a large class's state easier to audit and protect. It adds indirection; ordinary private final fields are usually enough for a small class. The data holder must not leak mutable references, or the encapsulation is superficial. Use this when grouping state clarifies ownership or when fields should become inaccessible after initialization.
