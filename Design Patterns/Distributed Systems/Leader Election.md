---
tags:
  - design-pattern
  - java
  - distributed-systems
  - leader-election
---
# Leader Election

Selects one node from a group to coordinate a task while the others follow. Distributed implementations require a protocol and shared coordination service.

~~~~java
record Lease(String owner,long expiresAt) {}
interface LeaseStore {
  boolean tryAcquire(String owner,long now,long ttlMillis);
}
final class Coordinator {
  private final LeaseStore leases; private final String node;
  Coordinator(LeaseStore s,String n){leases=s;node=n;}
  boolean attemptLeadership(long now){return leases.tryAcquire(node,now,5000);}
}
~~~~

Useful for schedulers and singleton background jobs across replicas. Benefits: avoids every node performing the same exclusive work. Pitfalls: network partitions, lease expiry, clock assumptions, and stale leaders. Use fencing tokens and a well-tested consensus/coordination system rather than hand-rolling election.

**Repository example:** [leader-election](https://github.com/iluwatar/java-design-patterns/tree/master/leader-election).

## Why coordination is hard

Choosing one leader in a single process is easy; choosing one across a network is difficult because a slow node can look like a failed node. Two servers may briefly believe they are leader during a partition. A correct design therefore uses a consensus-backed coordinator or database lease, plus fencing tokens so an old leader cannot continue writing after its lease expires.

Use leader election for work that truly needs one coordinator, such as periodic partition assignment. Keep leader duties idempotent and recoverable, and observe leadership changes. Election is not replication, and it does not make data consistent on its own. Homegrown timeouts are dangerous because clocks drift and pauses happen. Prefer a mature coordination library or cloud service, and test process crashes and network partitions.
