---
tags:
  - design-pattern
  - java
  - messaging
  - event-sourcing
---
# Event Sourcing

## The idea

Event Sourcing stores state changes as an append-only sequence of events. Current state is rebuilt by replaying those events, instead of storing only the latest row values.

For a bank account, events might say “deposited 500 cents” and “withdrew 100 cents.” The current balance is a projection of that history.

## Java example: applying account events

~~~~java
sealed interface AccountEvent permits Deposited, Withdrawn {}
record Deposited(int cents) implements AccountEvent {}
record Withdrawn(int cents) implements AccountEvent {}

final class Account {
  private int balanceCents;

  void apply(AccountEvent event) {
    switch (event) {
      case Deposited e -> balanceCents += e.cents();
      case Withdrawn e -> balanceCents -= e.cents();
    }
  }

  int balanceCents() { return balanceCents; }
}

class Demo {
  public static void main(String[] args) {
    Account account = new Account();
    account.apply(new Deposited(500));
    account.apply(new Withdrawn(100));
    System.out.println(account.balanceCents()); // 400
  }
}
~~~~

The event log would store the events, and replay would build a fresh Account. This snippet shows state application only; a real system must persist events before acknowledging commands.

## When it helps

Use Event Sourcing when audit history, time-travel queries, or rebuilding read models are core needs.

## Benefits and trade-offs

- Preserves a detailed history of what happened.
- Can rebuild state and derive different projections.
- Event schema changes and replay performance require planning.
- Correcting a mistake means appending a compensating event, not editing history.
- Privacy erasure and retention rules can be challenging.
- This is substantially more complex than storing current state; an audit table may be enough.

**Repository source:** [event-sourcing](https://github.com/iluwatar/java-design-patterns/tree/master/event-sourcing).
