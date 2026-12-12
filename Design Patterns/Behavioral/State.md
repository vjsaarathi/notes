---
tags:
  - design-pattern
  - java
  - behavioral
  - state
---
# State

## The idea

State lets an object change its behavior when its internal state changes. Instead of one class accumulating a large if/switch statement for every state, each state object handles the actions valid in that state.

## Java example: a simple order lifecycle

~~~~java
interface OrderState {
  OrderState pay();
  OrderState ship();
  String name();
}

final class Pending implements OrderState {
  public OrderState pay() { return new Paid(); }
  public OrderState ship() { throw new IllegalStateException("Pay before shipping"); }
  public String name() { return "pending"; }
}

final class Paid implements OrderState {
  public OrderState pay() { return this; }
  public OrderState ship() { return new Shipped(); }
  public String name() { return "paid"; }
}

final class Shipped implements OrderState {
  public OrderState pay() { return this; }
  public OrderState ship() { return this; }
  public String name() { return "shipped"; }
}

final class Order {
  private OrderState state = new Pending();
  void pay() { state = state.pay(); }
  void ship() { state = state.ship(); }
  String status() { return state.name(); }
}

class Demo {
  public static void main(String[] args) {
    Order order = new Order();
    order.pay();
    order.ship();
    System.out.println(order.status());
  }
}
~~~~

Each method delegates to the current state, which returns the next state. The Order object owns the current state and updates it after a transition.

## When it helps

Use State for order lifecycles, network connections, media players, workflow stages, or any object whose valid actions depend strongly on its current phase.

## Benefits and trade-offs

- State-specific rules stay together instead of spreading across conditionals.
- Invalid transitions can be rejected in one place.
- Adding states is explicit, but many small classes can be verbose.
- State transitions need one clear owner; avoid changing state from unrelated objects.
- For a tiny state set with little behavior, an enum and switch may be simpler.

## State vs Strategy

Both delegate behavior to interchangeable objects. State usually changes because the object's lifecycle advances and transitions may be controlled by the current state. Strategy is usually selected to choose an algorithm, such as a shipping cost calculation.

**Repository source:** [state](https://github.com/iluwatar/java-design-patterns/tree/master/state).
