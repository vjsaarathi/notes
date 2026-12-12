---
tags:
  - design-pattern
  - java
  - enterprise
  - business-delegate
---
# Business Delegate

Adds a presentation-facing interface that hides how business services are located and called. This was common in distributed enterprise systems.

~~~~java
interface CatalogService { String productName(String id); }
final class CatalogDelegate {
  private final CatalogService service;
  CatalogDelegate(CatalogService service){this.service=service;}
  String displayProduct(String id) {
    try { return service.productName(id); }
    catch(RuntimeException e){return "Catalog temporarily unavailable";}
  }
}
~~~~

Benefits: presentation code does not know transport or lookup details. Pitfalls: can become a redundant pass-through layer; modern dependency injection and typed clients may already provide the same boundary.

**Repository example:** [business-delegate](https://github.com/iluwatar/java-design-patterns/tree/master/business-delegate).

**Common uses:** Use it when a presentation tier needs a stable wrapper around locating and calling business services.


## Hide remote-call mechanics behind a local API

A Business Delegate gives application code a stable interface while handling remote service lookup, transport, or exception translation. A caller can ask `inventory.available(sku)` without knowing whether the implementation uses HTTP or another protocol.

This keeps UI/client code independent from service technology and centralizes endpoint configuration. Keep the delegate thin; it should not duplicate business rules or hide latency and failure. Remote calls can time out or be retried, so expose meaningful outcomes and deadlines. In modern systems, a typed client or injected adapter often fills this role with less custom machinery. Use it where it reduces coupling, not as an extra layer that merely renames methods.
