---
tags:
  - design-pattern
  - java
  - data-access
  - data-transfer-object
---
# Data Transfer Object (DTO)

## The idea

A DTO is a data shape used to transfer several related values across a boundary, such as an HTTP request, service call, or application layer. It is designed for transport and should not automatically become the domain model.

## Java example

~~~~java
record Customer(long id, String name, String email) {}
record CustomerResponse(String name, String email, int openOrders) {}

interface OrderQueries {
  int openOrdersFor(long customerId);
}

final class CustomerPresenter {
  private final OrderQueries orders;
  CustomerPresenter(OrderQueries orders) { this.orders = orders; }

  CustomerResponse response(Customer customer) {
    return new CustomerResponse(
        customer.name(),
        customer.email(),
        orders.openOrdersFor(customer.id()));
  }
}
~~~~

The response contains only fields the client needs, rather than exposing the internal Customer object. A request DTO can be separate and validated at the boundary because input and output rules are often different.

## When it helps

Use DTOs for network messages, REST request/response bodies, batch queries, or when a boundary should expose a stable subset of internal data.

## Benefits and trade-offs

- Bundles values into one transfer instead of many chatty calls.
- Defines a clear boundary contract.
- DTOs need mapping and versioning as APIs evolve.
- Avoid putting business rules or persistence operations into a DTO.
- Do not return sensitive fields just because they exist on an internal entity.

**Repository source:** [data-transfer-object](https://github.com/iluwatar/java-design-patterns/tree/master/data-transfer-object).
