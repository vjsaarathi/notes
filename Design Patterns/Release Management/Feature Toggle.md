---
tags:
  - design-pattern
  - java
  - release-management
  - feature-toggle
---
# Feature Toggle

Switches a behavior on or off through a controlled configuration decision. It enables gradual rollout, experiments, and emergency disablement.

~~~~java
interface Flags { boolean enabled(String name,String user); }
final class Checkout {
  private final Flags flags;
  Checkout(Flags f){flags=f;}
  String pay(String user) {
    if(flags.enabled("new-payment",user)) return "new flow";
    return "stable flow";
  }
}
~~~~

Benefits: decouple deployment from release and allow targeted rollout. Pitfalls: stale flags accumulate and multiply code paths; centralize, document, and remove temporary flags. Security decisions must not rely on a user-controlled flag.

**Repository example:** [feature-toggle](https://github.com/iluwatar/java-design-patterns/tree/master/feature-toggle).

**Common uses:** Use it for controlled rollouts, experiments, or emergency disabling of a feature.


## Choose behavior through configuration

A feature toggle selects a code path using configuration or a targeting rule. It can support gradual rollout, quick rollback, or hiding an incomplete feature:

~~~~java
if (flags.enabled("new-checkout", user.id())) {
  return newCheckout.place(order);
}
return oldCheckout.place(order);
~~~~

Give each toggle a purpose, owner, and removal date. Long-lived toggles create combinations that are hard to test. Separate release toggles from operational kill switches and experiments; their lifetimes differ. Ensure both paths work with the same data schema during rollout. Log which path a request uses, and never trust a client-controlled flag for authorization.
