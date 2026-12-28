---
tags:
  - design-pattern
  - java
  - microservices
  - api-gateway
---
# Microservices API Gateway

## The idea

An API Gateway is a client-facing entry point that routes requests to backend services. It can also handle edge concerns such as authentication, rate limits, request shaping, and response aggregation.

## Java example: routing a request

~~~~java
record Request(String path, String userId) {}
record Response(int status, String body) {}
interface Backend { Response handle(Request request); }

final class ApiGateway {
  private final Backend catalog;
  private final Backend orders;

  ApiGateway(Backend catalog, Backend orders) {
    this.catalog = catalog;
    this.orders = orders;
  }

  Response route(Request request) {
    if (request.userId() == null) return new Response(401, "Sign in required");
    if (request.path().startsWith("/catalog")) return catalog.handle(request);
    if (request.path().startsWith("/orders")) return orders.handle(request);
    return new Response(404, "Unknown route");
  }
}
~~~~

The gateway hides service addresses from the client. This sketch shows routing only; production gateways also need deadlines, request-size limits, metrics, and carefully designed authentication.

## When it helps

Use an API Gateway when clients should not know internal service topology or when edge policies must be applied consistently.

## Benefits and trade-offs

- Simplifies clients and centralizes routing.
- Can enforce consistent edge policies.
- Adds a network hop and a component that needs high availability.
- A gateway that accumulates business workflows becomes a new monolith.
- Services must still enforce authorization for their own data and operations.

**Repository source:** [microservices-api-gateway](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-api-gateway).
