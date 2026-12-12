---
tags:
  - design-pattern
  - java
  - behavioral
  - chain-of-responsibility
---
# Chain of Responsibility

## The idea

Chain of Responsibility sends a request through handlers. Each handler can process it, stop it, or pass it to the next handler. The sender does not need to know the full chain.

A web request, for example, may go through authentication, validation, and then an endpoint.

## Java example: signup validation

~~~~java
record Signup(String email, int age) {}
interface Handler {
  Handler setNext(Handler next);
  String check(Signup signup);
}
abstract class BaseHandler implements Handler {
  private Handler next;
  public Handler setNext(Handler next) { this.next = next; return next; }
  protected String pass(Signup signup) {
    return next == null ? "accepted" : next.check(signup);
  }
}
final class EmailHandler extends BaseHandler {
  public String check(Signup signup) {
    if (signup.email() == null || !signup.email().contains("@")) return "email is invalid";
    return pass(signup);
  }
}
final class AgeHandler extends BaseHandler {
  public String check(Signup signup) {
    if (signup.age() < 13) return "age requirement was not met";
    return pass(signup);
  }
}
class Demo {
  public static void main(String[] args) {
    Handler first = new EmailHandler();
    first.setNext(new AgeHandler());
    System.out.println(first.check(new Signup("ana@example.test", 20)));
    System.out.println(first.check(new Signup("invalid", 20)));
  }
}
~~~~

The chain order is visible at setup. A failing check returns immediately; a passing check forwards the request.

## When it helps

Use it for validation, HTTP middleware, logging filters, authorization checks, event routing, and support escalation. It helps when handlers are optional or their order may vary.

## Benefits and trade-offs

- Each handler has one responsibility and can be tested by itself.
- Handlers can be inserted or reordered without changing the sender.
- A request may reach the end without being handled; define a fallback result.
- Order affects behavior, so document and test it.
- For only two simple checks, ordinary conditionals may be easier to follow.

Decide whether a handler stops at the first match or allows several handlers to act. Those are different chain contracts.

**Repository source:** [chain-of-responsibility](https://github.com/iluwatar/java-design-patterns/tree/master/chain-of-responsibility).
