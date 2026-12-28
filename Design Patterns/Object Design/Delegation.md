---
tags:
  - design-pattern
  - java
  - object-design
  - delegation
---
# Delegation

## The idea

Delegation is a composition technique: an object forwards a specific responsibility to a helper that specializes in that work. It lets behavior be reused without subclassing.

## Java example

~~~~java
interface Formatter {
  String format(String text);
}
final class UppercaseFormatter implements Formatter {
  public String format(String text) { return text.toUpperCase(); }
}
final class Report {
  private final Formatter formatter;
  Report(Formatter formatter) { this.formatter = formatter; }
  String render(String body) { return formatter.format(body); }
}
class Demo {
  public static void main(String[] args) {
    Report report = new Report(new UppercaseFormatter());
    System.out.println(report.render("monthly report"));
  }
}
~~~~

Report delegates formatting and does not need to know how uppercasing is implemented. Another Formatter can be supplied without changing Report.

## When it helps

Use delegation when one class should rely on a focused helper for formatting, persistence, calculation, or another cohesive task.

## Benefits and trade-offs

- Encourages composition over inheritance.
- Responsibilities can be replaced or reused independently.
- Forwarding methods can become boilerplate if the boundary is not meaningful.
- Too many layers make it harder to find where behavior occurs.
- Keep the delegate's purpose narrow and visible.

Delegation is a general object-oriented technique used inside many patterns, including Decorator, Proxy, and Strategy.

**Repository source:** [delegation](https://github.com/iluwatar/java-design-patterns/tree/master/delegation).
