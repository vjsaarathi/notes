---
tags:
  - design-pattern
  - java
  - data-processing
  - map-reduce
---
# Map-Reduce

Transforms each input independently with a map step, then combines mapped outputs with a reduce step. It can run in parallel across partitions.

~~~~java
import java.util.*;
record Sale(String region,int cents) {}
List<Sale> sales=List.of(new Sale("west",500),new Sale("east",700),new Sale("west",250));
Map<String,Integer> totals=sales.parallelStream()
    .collect(java.util.stream.Collectors.groupingBy(
        Sale::region,
        java.util.stream.Collectors.summingInt(Sale::cents)));
~~~~

Useful for aggregations over large independent datasets. Benefits: clear transformation stages and parallel potential. Pitfalls: parallel streams are not always faster; shared side effects break correctness; distributed processing requires serialization, fault handling, and data partition choices beyond Java streams.

**Repository example:** [map-reduce](https://github.com/iluwatar/java-design-patterns/tree/master/map-reduce).

## Map independently, then combine

Map Reduce splits a large data task into independent mapping and combining stages. For word counts, map each document to word counts, then add counts for matching words. Java streams demonstrate the idea locally:

~~~~java
Map<String, Long> counts = lines.stream()
    .flatMap(line -> Arrays.stream(line.toLowerCase().split("\\W+")))
    .filter(word -> !word.isBlank())
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
~~~~

Distributed MapReduce partitions input and runs maps near data, then groups values by key for reduction. Operations should be deterministic, and associative reducers combine partial results cleanly. Use it for large batch analytics, not small interactive requests where setup and shuffle cost dominate. Plan for skewed keys, failed workers, duplicate execution, and input format changes; do not assume a map task runs exactly once.
