---
tags:
  - ddia
  - transactions
  - isolation
  - acid
  - distributed-systems
source-chapter: 7
aliases:
  - 'Transactions'
---
# Transactions

Transactions bundle operations with defined behavior under errors and concurrency. “Transactional” alone does not say which anomalies are prevented. Ask what can be observed when operations overlap.

```mermaid
sequenceDiagram
  participant A as Transaction A
  participant DB as Database
  participant B as Transaction B
  A->>DB: read invariant-related rows
  B->>DB: read same logical state
  A->>DB: attempt update
  B->>DB: attempt conflicting update
  DB-->>A: commit or abort under isolation rule
  DB-->>B: commit or abort under isolation rule
```

Isolation determines whether both updates can commit. The application must still encode the invariant in a constraint, lock, or serializable transaction where needed.

## ACID concerns
- **Atomicity:** changes appear together or not at all.
- **Consistency:** application invariants hold before and after committed work; the database enforces only rules it knows.
- **Isolation:** concurrent work follows a specified model.
- **Durability:** committed changes survive the failures in the promise.

Implementations differ; read the actual isolation contract.

## Common anomalies
- **Dirty read:** observe uncommitted data.
- **Lost update:** concurrent read-modify-write operations overwrite each other.
- **Write skew:** transactions read overlapping facts and update different rows, jointly violating an invariant.
- **Phantom:** repeating a predicate query sees rows appear or disappear.

Snapshot isolation gives a stable view but does not automatically prevent write skew. Serializability aims for an outcome equivalent to some serial order, using locks or conflict detection.

## Concurrency choices
Pessimistic locks block conflicts but can deadlock. Optimistic checks allow concurrency and abort on conflict; they work well at low contention. Version columns protect individual records. Serializable execution is attractive for cross-record invariants if throughput and retries are acceptable.

Retries must be safe and deterministic; they should not repeat external effects unintentionally.

## Transaction boundaries
A single-record transaction does not necessarily make related records atomic. A funds transfer must update both accounts or neither. Across services or databases, local transactions are insufficient; use coordination or an explicit workflow with idempotency and compensation.

## Example: seat reservation
Two customers try to reserve the last seat. A check-then-insert race may let both succeed. A unique constraint on flight and seat encodes the invariant at the database. Payment and ticket issuance cross service boundaries and need explicit states, idempotency, and reconciliation.

## Ask precisely
Which invariant must hold? Which rows or predicates participate? Which anomalies are acceptable? How are aborts retried? Can retries repeat external effects? Does the transaction cross a process boundary?

## Further study
[PostgreSQL concurrency control](https://www.postgresql.org/docs/current/mvcc.html) describes MVCC and isolation in one concrete database; it is not a universal contract.

## Connections
[[Replication]] concerns how copies converge; transactions concern which changes form one unit. [[Consistency and Consensus]] covers global ordering. [[Stream Processing]] coordinates offsets, state, and output.

For concrete concurrent schedules, see [[15 - Deep Dive - Transaction Anomalies]].
