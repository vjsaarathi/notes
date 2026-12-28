---
tags:
  - design-pattern
  - java
  - microservices
  - client-side-ui-composition
---
# Client-Side UI Composition

## The idea

The client assembles a screen from independently owned UI fragments. A dashboard might load billing, inventory, and account panels from separate services or frontend modules.

## Java example: composing view models

~~~~java
record Panel(String title, String body) {}
final class Dashboard {
  java.util.List<Panel> compose(Panel billing, Panel inventory) {
    return java.util.List.of(billing, inventory);
  }
}
~~~~

In a web application, the browser or mobile client would request each panel and render them as they arrive. This Java model demonstrates the composition boundary without tying the example to a specific UI framework.

## When it helps

Use client-side composition when teams own distinct product areas and need to deploy or render their UI sections independently.

## Benefits and trade-offs

- Teams can own and release UI fragments separately.
- The client can show one panel while another is still loading.
- Client code must handle fragment failures, loading states, and shared navigation.
- Many parallel calls can burden the client and backend.
- Define shared accessibility, styling, and authentication behavior.

**Repository source:** [microservices-client-side-ui-composition](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-client-side-ui-composition).

## Assemble service-owned parts in the client

Client-side UI Composition lets a browser or app combine pieces supplied by different services. A product page can render description, inventory, and recommendations as separate components. The frontend owns the final layout while services own feature data and behavior.

This supports independent teams and deployments but moves integration to the client: calls can fail at different times and latency adds up. Define loading and error states per component, set timeouts, and never expose internal service credentials in the browser. If one page needs many backend calls, a Backend for Frontend or server-side aggregator can reduce client complexity. Shared design, accessibility, and security contracts keep composed parts coherent.
