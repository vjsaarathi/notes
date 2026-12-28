---
tags:
  - design-pattern
  - java
  - architecture
  - service-layer
---
# Service Layer

## The idea

Service Layer exposes application operations through a clear API and coordinates the work needed for each use case. It often sits between controllers and domain/persistence code.

## Java example

~~~~java
record TransferResult(boolean completed, String message) {}
interface Accounts {
  int balance(String id);
  void debit(String id, int cents);
  void credit(String id, int cents);
}
interface Transaction { void run(Runnable operation); }

final class TransferService {
  private final Accounts accounts;
  private final Transaction transaction;
  TransferService(Accounts accounts, Transaction transaction) {
    this.accounts = accounts;
    this.transaction = transaction;
  }

  TransferResult transfer(String from, String to, int cents) {
    if (cents <= 0) return new TransferResult(false, "Amount must be positive");
    try {
      transaction.run(() -> {
        if (accounts.balance(from) < cents) {
          throw new IllegalStateException("Insufficient funds");
        }
        accounts.debit(from, cents);
        accounts.credit(to, cents);
      });
      return new TransferResult(true, "Transfer complete");
    } catch (IllegalStateException failure) {
      return new TransferResult(false, failure.getMessage());
    }
  }
}
~~~~

The service defines one application operation and ensures both updates run within a transaction. A controller can translate the result to HTTP or UI output.

## When it helps

Use a Service Layer when several UI or API entry points should share the same use cases, or when a workflow coordinates repositories and transactions.

## Benefits and trade-offs

- Gives clients a stable application API.
- Centralizes use-case coordination and transaction boundaries.
- A service can become a pass-through or accumulate unrelated methods.
- Keep methods cohesive and move durable business invariants into domain objects.
- Avoid returning transport-specific response objects from core services.

**Repository source:** [service-layer](https://github.com/iluwatar/java-design-patterns/tree/master/service-layer).
