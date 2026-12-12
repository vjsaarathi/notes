---
tags:
  - design-pattern
  - java
  - domain
  - money
---
# Money

## The idea

Money represents an amount together with its currency and defines safe operations on that value. It prevents common errors such as adding dollars to yen or using binary floating-point for prices.

## Java example

~~~~java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Currency;

record Money(BigDecimal amount, Currency currency) {
  Money {
    if (amount == null || currency == null) throw new IllegalArgumentException();
    amount = amount.setScale(currency.getDefaultFractionDigits(), RoundingMode.HALF_EVEN);
  }

  Money plus(Money other) {
    requireSameCurrency(other);
    return new Money(amount.add(other.amount), currency);
  }

  private void requireSameCurrency(Money other) {
    if (!currency.equals(other.currency)) {
      throw new IllegalArgumentException("Convert currencies before adding");
    }
  }
}

class Demo {
  public static void main(String[] args) {
    Currency usd = Currency.getInstance("USD");
    Money subtotal = new Money(new BigDecimal("10.25"), usd);
    Money fee = new Money(new BigDecimal("2.50"), usd);
    System.out.println(subtotal.plus(fee));
  }
}
~~~~

BigDecimal is constructed from strings to avoid inheriting a floating-point approximation. Currency conversion should be a separate operation with an explicit exchange rate and timestamp.

## When it helps

Use Money for prices, balances, invoices, refunds, and any financial amount where rounding and currency rules matter.

## Benefits and trade-offs

- Prevents mixing amounts from different currencies.
- Centralizes rounding and arithmetic rules.
- Currency minor-unit scales and rounding policies vary.
- Taxes, exchange rates, and rounding points need explicit domain rules.
- Avoid doubles for exact monetary arithmetic.

**Repository source:** [money](https://github.com/iluwatar/java-design-patterns/tree/master/money).
