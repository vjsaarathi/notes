---
tags:
  - ddia
  - reliability
  - scalability
  - maintainability
  - distributed-systems
  - reliability-scalability-maintainability
source-chapter: 1
aliases:
  - 'Reliability, Scalability, Maintainability'
---
# Reliability, Scalability, and Maintainability

These are separate goals. A system can be fast but unreliable, available but incorrect, or scalable yet impossible to operate. Turn each adjective into an observable promise before debating architecture.

## Reliability means correct service under adverse conditions
Reliability is not merely “servers are up.” A service is reliable when it continues to meet intended behavior despite faults: returning the right balance, enforcing authorization, and preserving data after restart.

Distinguish a **fault** (a component or condition that can cause trouble) from a **failure** (a user-visible deviation). Good design contains faults before they become failures. Redundant copies help with independent hardware faults, but identical replicas can all share a bad release or corrupted input.
- **Hardware faults:** disks, power, memory, machines. Decide whether state has another durable copy.
- **Software faults:** deterministic bugs can affect every replica. Validation, limits, staged rollout, and diversity reduce blast radius.
- **Human/operational faults:** wrong commands and misunderstood dashboards are foreseeable. Safe defaults, dry runs, reversible changes, and tested recovery help.

Availability is the fraction of time a defined service is usable. “99.9% uptime” is incomplete unless it specifies which requests count, the measurement window, errors, and acceptable latency.

## Scalability is a workload question
Name what grows: reads/writes per second, record sizes, active users, fan-out, retained history, or burst shape. Average rate can hide the hard case. A social feed may be dominated by one popular account; analytics by a few large scans.
- **Latency:** time one operation takes.
- **Response time:** service time plus queueing and waits.
- **Throughput:** completed work per unit time.
- **Tail latency:** slow percentiles such as p95 or p99. Fan-out requests are often limited by their slowest branch.

Scaling up adds capacity to one machine; scaling out spreads work and introduces network calls, placement, retries, and partial failure. A hot key can leave one node saturated while others idle. Include skew, replication, repair work, and failure headroom in capacity plans.

## Maintainability
- **Operability:** make health visible, recovery routine, and tasks safe.
- **Simplicity:** limit the concepts maintainers must hold in mind.
- **Evolvability:** make system and data changes gradual.

Clear ownership, useful metrics, documented invariants, reversible migrations, and replaceable boundaries support all three.

## Example: checkout
A useful promise: “For a valid request, never charge twice; return a final or explicitly pending order state within five seconds.” This points toward idempotency keys, durable order state, timeouts, and reconciliation. A workload model includes promotion bursts. Operators need to find and safely replay stuck orders.

## Questions
What does the user observe as success? Which faults are independent? What workload and latency percentile matter? How will an operator recover from partial failure?

## Connections
[[Replication]] improves resilience but adds lag and conflicts. [[Partitioning]] adds capacity but creates routing and skew concerns. [[Encoding and Evolution]] supports maintainability because data outlives a deployment.
