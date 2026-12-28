---
tags:
  - design-pattern
  - java
  - data-access
  - transaction-script
---
# Transaction Script

## The idea

Transaction Script organizes business logic as procedures, with each procedure handling one request or transaction. It is a direct and understandable approach for straightforward workflows.

## Java example

~~~~java
interface AccountStore {
  int balanceCents(String accountId);
  void setBalanceCents(String accountId, int cents);
}
interface Transaction {
  void run(Runnable work);
}
final class TransferScript {
  private final AccountStore accounts;
  private final Transaction transaction;

  TransferScript(AccountStore accounts, Transaction transaction) {
    this.accounts = accounts;
    this.transaction = transaction;
  }

  void transfer(String from, String to, int cents) {
    if (cents <= 0) throw new IllegalArgumentException("Amount must be positive");
    transaction.run(() -> {
      int available = accounts.balanceCents(from);
      if (available < cents) throw new IllegalStateException("Insufficient funds");
      accounts.setBalanceCents(from, available - cents);
      accounts.setBalanceCents(to, accounts.balanceCents(to) + cents);
    });
  }
}
~~~~

The transaction wrapper makes both updates commit or roll back together. The script expresses the steps for this one use case.

## When it helps

Use Transaction Script for small applications, CRUD workflows, or use cases with a few simple rules and little shared domain behavior.

## Benefits and trade-offs

- Easy to read, test, and connect to a request.
- Does not require a large domain object model.
- Similar business rules may be duplicated across scripts.
- A growing script can become difficult to maintain when rules interact.
- If many operations share behavior around the same concepts, a Domain Model may fit better.

**Repository source:** [transaction-script](https://github.com/iluwatar/java-design-patterns/tree/master/transaction-script).
