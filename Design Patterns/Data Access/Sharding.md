---
tags:
  - design-pattern
  - java
  - data-access
  - sharding
---
# Sharding

Splits a dataset horizontally across multiple database nodes. Each shard stores a subset of records, often chosen by a stable partition key.

**Use it for:** datasets or throughput that exceed one database's practical capacity. **Benefits:** storage and write load can scale across nodes. **Pitfalls:** cross-shard joins and transactions become hard; uneven keys create hot shards; changing shard count can require expensive rebalancing. Do not shard before measuring and exhausting simpler scaling choices.

~~~~java
import java.util.List;

record Shard(String name) {}
final class ShardRouter {
  private final List<Shard> shards;
  ShardRouter(List<Shard> shards){this.shards=List.copyOf(shards);}

  Shard forCustomer(String customerId) {
    int index=Math.floorMod(customerId.hashCode(),shards.size());
    return shards.get(index);
  }
}
~~~~

The routing key must be stable and queries should usually include it. This modulo example remaps many customers when shard count changes; consistent hashing or a routing table supports smoother rebalancing.

**Repository example:** [sharding](https://github.com/iluwatar/java-design-patterns/tree/master/sharding).

## Route records to partitions

Sharding divides records across independent databases or partitions. A shard key determines where a record lives. A simple hash router could choose a shard:

~~~~java
int shardFor(long customerId, int shardCount) {
  return Math.floorMod(Long.hashCode(customerId), shardCount);
}
~~~~

A real system maps that number to a shard client. Sharding can increase storage and write capacity, but makes cross-shard joins, transactions, backups, and resharding harder. Choose a key that distributes load and matches common queries; hot keys can overload one shard. Do not shard preemptively: first measure indexing, query tuning, and vertical scaling. Treat routing metadata and migration procedures as critical production data.
