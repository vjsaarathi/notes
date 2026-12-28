---
tags:
  - design-pattern
  - java
  - concurrency
  - monitor
---
# Monitor Object

Encapsulates shared state with synchronization that protects its invariants. Java intrinsic monitors are used by synchronized methods and blocks. Use a monitor when several related fields must be checked and updated atomically.

~~~~java
final class BankAccount {
  private int cents;

  synchronized void deposit(int amount) {
    if (amount <= 0) throw new IllegalArgumentException("amount");
    cents += amount;
  }

  synchronized boolean withdraw(int amount) {
    if (amount <= 0) throw new IllegalArgumentException("amount");
    if (cents < amount) return false;
    cents -= amount;
    return true;
  }

  synchronized int balance() { return cents; }
}
~~~~

The same monitor protects the check and update, preserving the rule that balance cannot go below zero. Keep critical sections short. Avoid calling unknown callbacks while holding a lock; consistent lock ordering helps prevent deadlocks.

**Repository example:** [monitor](https://github.com/iluwatar/java-design-patterns/tree/master/monitor).

## Lock the invariant, not just one method

A monitor combines shared state with a lock and conditions for waiting. In Java, `synchronized` uses an object's intrinsic monitor. All reads and writes of a protected invariant must follow the same locking rule:

~~~~java
final class Counter {
  private int value;
  synchronized void increment() { value++; }
  synchronized int value() { return value; }
}
~~~~

Use a monitor for small related state. Lock on a private object or synchronized instance methods; avoid public strings, boxed values, or objects another component can lock. Keep synchronized sections short and do not call unknown code while holding the lock. Prefer `BlockingQueue` for producer-consumer coordination, and `Lock` when timed acquisition or multiple conditions are needed. A synchronized write paired with an unsynchronized read can still expose stale or inconsistent state.
