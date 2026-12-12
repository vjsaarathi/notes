---
tags:
  - design-pattern
  - java
  - testing
  - service-stub
---
# Service Stub

## The idea

A Service Stub is a small, predictable substitute for a real external service. It returns controlled responses so local code and tests do not depend on network access or a live system.

## Java example

~~~~java
interface ExchangeRates {
  double usdToEur();
}
final class CurrencyConverter {
  private final ExchangeRates rates;
  CurrencyConverter(ExchangeRates rates) { this.rates = rates; }
  double dollarsToEuros(double dollars) {
    return dollars * rates.usdToEur();
  }
}
final class FixedRateStub implements ExchangeRates {
  public double usdToEur() { return 0.9; }
}
class Demo {
  public static void main(String[] args) {
    CurrencyConverter converter = new CurrencyConverter(new FixedRateStub());
    System.out.println(converter.dollarsToEuros(10));
  }
}
~~~~

The stub makes the example deterministic. It is intentionally simpler than a production HTTP client and does not simulate every network condition.

## When it helps

Use a stub in unit tests, local development, demos, and offline workflows when a dependency needs predictable responses.

## Benefits and trade-offs

- Tests are fast and independent of remote availability.
- Specific success and failure cases can be reproduced.
- A stub does not prove the real service contract works.
- Add integration or contract tests to compare the real adapter with the expected API.
- Do not let a fake silently diverge from the real service's behavior.

**Repository source:** [service-stub](https://github.com/iluwatar/java-design-patterns/tree/master/service-stub).
