---
tags:
  - ddia
  - deep-dive
  - transactions
  - isolation
  - distributed-systems
  - deep-dive-transaction-anomalies
aliases: [Transaction Anomalies]
---
# Deep Dive: Transaction Anomalies

This note gives concrete schedules for reasoning about concurrent transactions. A schedule is a timeline of operations from multiple transactions. The key question is which invariant the application needs, then which database guarantee actually protects it.

## Lost update

Two transactions read the same value, independently compute a replacement, and both write. The later write erases the earlier one.

| Time | Transaction A | Transaction B |
|---|---|---|
| 1 | Read balance = 100 | |
| 2 | | Read balance = 100 |
| 3 | Write 90 after spending 10 | |
| 4 | | Write 80 after spending 20 |

The final value is 80, though the intended result was 70. A database can prevent this with a row lock, atomic increment, compare-and-set version, or stronger isolation. Re-reading then writing in application code is not automatically safe.

## Write skew

Write skew is subtler: transactions read a shared condition but modify different rows, so row-level conflict detection may allow both.

Imagine a clinic requires at least one doctor on call. A and B each see two doctors on call, then independently mark themselves off call. Each transaction writes a different row. The resulting state violates the rule although neither overwrote the other's row.

Protect the invariant by locking a shared guard row, enforcing an equivalent database constraint where possible, or using serializable isolation with retry handling. “We use snapshot isolation” does not by itself settle the question.

## Dirty reads, non-repeatable reads, and phantoms

A dirty read sees data another transaction may later roll back. A non-repeatable read sees a row change between two reads. A phantom appears when a repeated predicate query returns a different set of rows because another transaction inserted or deleted a matching record.

These are different anomalies, and an isolation-level label may treat them differently across products. Test the actual engine with a minimal two-session schedule.

## Isolation levels are contracts, not rankings

A useful comparison asks which anomalies are prevented, how transactions see snapshots, and what serialization conflicts trigger an abort. Do not assume that identically named levels behave identically across products.

When a transaction aborts due to a conflict, application code must retry the entire logical unit. Retrying only the final statement can reuse decisions made from a stale snapshot. External effects such as sending an email should occur after commit or through a transactional outbox.

## A repeatable method

1. State the invariant in one sentence.
2. List all records or predicates that participate.
3. Write two concurrent transaction timelines.
4. Determine what each transaction can see.
5. Find a possible committed state that breaks the invariant.
6. Choose a constraint, lock, or isolation guarantee that rules it out.
7. Test the retry and timeout behavior.

## Example: inventory

Invariant: available quantity never falls below zero. A conditional update such as “decrement only if quantity is positive” can protect a single row. If availability depends on multiple warehouses or reservation records, the invariant crosses rows and needs a wider transaction or an explicitly modeled reservation protocol.

## Connections

[[07 - Transactions]] gives the overview. [[Consistency and Consensus]] addresses ordering across nodes. [[05 - Replication]] addresses copies, which is a separate problem from isolating concurrent transactions.
