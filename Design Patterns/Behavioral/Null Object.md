---
tags:
  - design-pattern
  - java
  - behavioral
  - null-object
---
# Null Object

## The idea

Null Object provides a safe implementation of an interface for the “nothing to do” case. Instead of checking for null every time, callers receive an object that follows the same contract and performs a defined no-op or default behavior.

## Java example: optional notifications

~~~~java
interface Notifier {
  void send(String message);
}

final class EmailNotifier implements Notifier {
  public void send(String message) {
    System.out.println("Email sent: " + message);
  }
}

final class SilentNotifier implements Notifier {
  public void send(String message) {
    // Notifications are intentionally disabled.
  }
}

final class OrderService {
  private final Notifier notifier;
  OrderService(Notifier notifier) { this.notifier = notifier; }

  void completeOrder() {
    System.out.println("Order completed");
    notifier.send("Your order is ready");
  }
}

class Demo {
  public static void main(String[] args) {
    OrderService quiet = new OrderService(new SilentNotifier());
    quiet.completeOrder(); // No null check is needed.
  }
}
~~~~

OrderService always has a Notifier, so its code has one straightforward path. The chosen implementation determines whether a message is sent.

## When it helps

Use Null Object for optional logging, notifications, metrics, or default strategies when “do nothing” is a valid behavior.

## Benefits and trade-offs

- Removes repeated null checks and simplifies callers.
- Keeps the interface stable for enabled and disabled behavior.
- A silent object can hide a configuration error if sending was expected.
- Do not use it when absence means “not found,” “not authorized,” or another condition callers must handle.
- Name the no-op clearly so the behavior is intentional.

**Repository source:** [null-object](https://github.com/iluwatar/java-design-patterns/tree/master/null-object).
