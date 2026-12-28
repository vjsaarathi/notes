---
tags:
  - design-pattern
  - java
  - domain
  - domain-model
---
# Domain Model

## The idea

A Domain Model represents business concepts as objects that combine state with the rules that apply to that state. It is useful when the domain has behavior and invariants, not just fields to store.

## Java example

~~~~java
final class BankAccount {
  private int balanceCents;

  BankAccount(int openingBalanceCents) {
    if (openingBalanceCents < 0) throw new IllegalArgumentException();
    balanceCents = openingBalanceCents;
  }

  void deposit(int amountCents) {
    if (amountCents <= 0) throw new IllegalArgumentException("Deposit must be positive");
    balanceCents += amountCents;
  }

  void withdraw(int amountCents) {
    if (amountCents <= 0 || amountCents > balanceCents) {
      throw new IllegalStateException("Withdrawal is not allowed");
    }
    balanceCents -= amountCents;
  }

  int balanceCents() { return balanceCents; }
}
~~~~

The account protects its own invariant: its balance cannot become negative through the public methods. Callers cannot bypass that rule by setting the field directly.

## When it helps

Use a Domain Model when business rules are rich, interact with each other, and belong naturally to domain concepts such as Account, Order, or Reservation.

## Benefits and trade-offs

- Keeps invariants close to the data they protect.
- Makes domain behavior easier to discover and test.
- A rich model needs thoughtful boundaries and can take more design effort.
- Avoid mixing database sessions, HTTP concerns, and UI formatting into domain objects.
- For a simple workflow with few rules, Transaction Script may be less complicated.

**Repository source:** [domain-model](https://github.com/iluwatar/java-design-patterns/tree/master/domain-model).
