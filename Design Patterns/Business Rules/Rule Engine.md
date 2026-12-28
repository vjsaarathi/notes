---
tags:
  - design-pattern
  - java
  - business-rules
  - rule-engine
---
# Rule Engine

Stores business decisions as separate rules and evaluates matching rules against a context, rather than nesting all decisions in one large conditional.

~~~~java
import java.util.*;
record Loan(int cents,int score) {}
interface Rule { boolean matches(Loan loan); }
final class HighRiskRule implements Rule {
  public boolean matches(Loan l){return l.score()<600;}
}
final class LoanRules {
  private final List<Rule> rules=List.of(new HighRiskRule());
  boolean rejected(Loan loan){return rules.stream().anyMatch(r->r.matches(loan));}
}
~~~~

Useful when rules change often or can be configured by domain experts. Benefits: isolated and testable decisions. Pitfalls: rule order/conflicts, debugging, and a homemade DSL can grow complex. For simple stable rules, plain methods are clearer.

**Repository example:** [rule-engine](https://github.com/iluwatar/java-design-patterns/tree/master/rule-engine).

## Turn changing rules into data or strategies

A rule engine evaluates conditions and actions against facts. This helps when business rules change frequently or need configuration by domain experts. A small Java version can use predicates and actions:

~~~~java
record Order(int cents, boolean member) {}
record Rule(Predicate<Order> applies, Function<Order, Integer> discount) {}
Rule memberDiscount = new Rule(Order::member, order -> order.cents() / 10);
int discount = memberDiscount.applies().test(order)
    ? memberDiscount.discount().apply(order) : 0;
~~~~

For a handful of stable rules, ordinary `if` statements are easier to debug. As rules grow, define precedence, conflict resolution, explanations (“which rule fired?”), versioning, and audit behavior. Never execute untrusted rule code. Validate configuration before publishing it, and test boundary cases. A full rule-management platform is costly; adopt one only when the volume and change process justify it.
