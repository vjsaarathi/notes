---
tags:
  - design-pattern
  - java
  - data-access
  - unit-of-work
---
# Unit of Work

## The idea

Unit of Work tracks changes made during one business operation and coordinates writing them as one transaction. Either all related database changes commit, or the transaction rolls them back.

## Java example: account transfer boundary

~~~~java
interface Transaction {
  void begin();
  void commit();
  void rollback();
}
interface Accounts {
  int balance(String id);
  void debit(String id, int cents);
  void credit(String id, int cents);
}

final class TransferService {
  private final Transaction transaction;
  private final Accounts accounts;

  TransferService(Transaction transaction, Accounts accounts) {
    this.transaction = transaction;
    this.accounts = accounts;
  }

  void transfer(String from, String to, int cents) {
    if (cents <= 0) throw new IllegalArgumentException("Amount must be positive");
    transaction.begin();
    try {
      if (accounts.balance(from) < cents) {
        throw new IllegalStateException("Insufficient funds");
      }
      accounts.debit(from, cents);
      accounts.credit(to, cents);
      transaction.commit();
    } catch (RuntimeException failure) {
      transaction.rollback();
      throw failure;
    }
  }
}
~~~~

A real transaction implementation would connect begin, commit, and rollback to the same database transaction. Many ORM frameworks provide a Unit of Work through their session or transaction API.

## When it helps

Use it when one use case updates several records that must remain consistent, such as transferring money or changing an order and its line items.

## Benefits and trade-offs

- Groups related writes into one atomic unit.
- Reduces repeated writes and coordinates change tracking.
- Long transactions hold locks and can grow memory use.
- Rollback failure should not hide the original failure.
- It does not create a distributed transaction across independent services; use an outbox or saga there.

**Repository source:** [unit-of-work](https://github.com/iluwatar/java-design-patterns/tree/master/unit-of-work).
