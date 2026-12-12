---
tags:
  - design-pattern
  - java
  - creational
  - multiton
---
# Multiton

## The idea

Multiton keeps one shared instance per key rather than one instance for the whole class. Each key identifies a separately shared object, such as a client for each configured region.

## Java example

~~~~java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;

final class RegionClient {
  private static final ConcurrentMap<String, RegionClient> CLIENTS =
      new ConcurrentHashMap<>();

  static RegionClient forRegion(String region) {
    if (region == null || region.isBlank()) throw new IllegalArgumentException();
    return CLIENTS.computeIfAbsent(region, RegionClient::new);
  }

  private final String region;
  private RegionClient(String region) { this.region = region; }
  String region() { return region; }
}

class Demo {
  public static void main(String[] args) {
    RegionClient west = RegionClient.forRegion("west");
    RegionClient again = RegionClient.forRegion("west");
    RegionClient east = RegionClient.forRegion("east");
    System.out.println(west == again); // true
    System.out.println(west == east);  // false
  }
}
~~~~

The concurrent map safely creates one object for each key. The static cache means instances live for the process lifetime, which is a significant design decision.

## When it helps

Use Multiton only for a small, bounded set of named shared resources, such as a known set of service regions or device connections.

## Benefits and trade-offs

- Reuses an instance per known key.
- Centralizes identity and creation for the keyed objects.
- Dynamic keys can grow the map forever and cause a memory leak.
- Global instances hide dependencies and make test cleanup difficult.
- A dependency-injected map is usually clearer when callers can provide the registry.

**Repository source:** [multiton](https://github.com/iluwatar/java-design-patterns/tree/master/multiton).
