---
tags:
  - design-pattern
  - java
  - functional
  - collection-pipeline
---
# Collection Pipeline

Processes a collection through sequential transformations such as filter, map, and reduce. Java Streams provide this style directly.

~~~~java
record Item(String name,int cents,boolean active) {}
int total=shelf.stream()
    .filter(Item::active)
    .mapToInt(Item::cents)
    .sum();
~~~~

Useful for readable data transformation. Benefits: each stage expresses one step; pipelines can be lazy and composed. Pitfalls: avoid side effects inside stream operations, know that streams are single-use, and do not assume parallelStream is automatically faster.

**Repository example:** [collection-pipeline](https://github.com/iluwatar/java-design-patterns/tree/master/collection-pipeline).

## Read a collection transformation in stages

A collection pipeline applies operations such as filtering, mapping, and reducing to a collection. For example, total paid invoices:

~~~~java
int total = invoices.stream()
    .filter(Invoice::paid)
    .mapToInt(Invoice::cents)
    .sum();
~~~~

Read it as “keep paid invoices, convert each to cents, add the results.” Stream operations are lazy until a terminal operation such as `sum` or `toList`; intermediate steps usually do not mutate the source. Use this style for clear transformations. Avoid side effects inside `map` and `filter`, and do not reuse a stream after a terminal operation. For complex flows, name intermediate values or use a loop. Concision is useful only when it improves understanding.
