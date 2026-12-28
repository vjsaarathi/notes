---
tags:
  - design-pattern
  - java
  - architecture
  - anti-corruption-layer
---
# Anti-Corruption Layer

## The idea

An Anti-Corruption Layer translates between systems with different models so that an external or legacy system's concepts do not leak into the new domain. It often combines an adapter, facade, and explicit mapping rules.

## Java example

~~~~java
record LegacyStock(String sku, int availableUnits, String statusCode) {}
record InventoryItem(String productId, int quantity, boolean sellable) {}

interface LegacyInventoryApi {
  LegacyStock find(String sku);
}

final class InventoryTranslator {
  private final LegacyInventoryApi legacy;
  InventoryTranslator(LegacyInventoryApi legacy) { this.legacy = legacy; }

  InventoryItem find(String productId) {
    LegacyStock row = legacy.find(productId);
    if (row == null) throw new IllegalArgumentException("Unknown product");
    boolean active = "A".equals(row.statusCode());
    return new InventoryItem(row.sku(), row.availableUnits(),
        active && row.availableUnits() > 0);
  }
}
~~~~

The new domain receives InventoryItem, not LegacyStock. The translation captures legacy codes and semantics in one boundary.

## When it helps

Use this layer for legacy migrations, vendor integrations, or connecting two bounded contexts with different terminology.

## Benefits and trade-offs

- Protects the new domain model from external naming and quirks.
- Makes field conversions and status mappings testable.
- The translation itself is business-critical code and needs careful tests.
- Dropping a field or collapsing two meanings can corrupt data.
- A simple stable integration may only need a small adapter.

Document how unknown statuses and missing fields are handled.

**Repository source:** [anti-corruption-layer](https://github.com/iluwatar/java-design-patterns/tree/master/anti-corruption-layer).
