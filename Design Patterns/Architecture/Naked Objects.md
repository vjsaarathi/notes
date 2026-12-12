---
tags:
  - design-pattern
  - java
  - architecture
  - naked-objects
---
# Naked Objects

Builds a UI by exposing domain objects and their operations directly, often through a framework that generates forms and actions from the model.

~~~~java
final class Account {
  private int cents;
  public int balance(){return cents;}
  public void deposit(int amount) {
    if(amount<=0) throw new IllegalArgumentException();
    cents+=amount;
  }
}
~~~~

The domain object's public actions can drive generated UI. Benefits: rapid CRUD-style app development and close alignment between UI and model. Pitfalls: exposing internal operations can create security and usability problems; explicit presentation layers are better for highly tailored workflows.

**Repository example:** [naked-objects](https://github.com/iluwatar/java-design-patterns/tree/master/naked-objects).

**Common uses:** Use it for internal CRUD tools where domain operations map cleanly to a generated interface.


## When this approach fits

Naked Objects builds much of the user interface directly from domain objects and their operations. A framework can render an object's properties and actions, so a `Customer` exposing `changeAddress` and `placeOrder` can drive a generated interface without a separate controller for every action.

This can speed up prototypes and data-centric internal tools, and it encourages visible domain behavior. It works best when users can work directly with domain concepts. It is less suitable for highly branded, task-oriented experiences because generated screens may expose too much detail or awkward workflows. Never expose sensitive methods merely because a framework can render them; authorization and validation must remain explicit. Use a dedicated UI layer when interaction design needs to diverge from the object model.
