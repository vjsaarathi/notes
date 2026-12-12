---
tags:
  - design-pattern
  - java
  - microservices
  - backends-for-frontends
---
# Backends for Frontends (BFF)

## The idea

A BFF gives a particular client experience its own backend API. A mobile app, desktop website, and admin console may need different payload sizes and operations, so one generic API can force clients to over-fetch or reshape data.

## Java example

~~~~java
record Customer(String name, String email) {}
record MobileProfile(String name) {}
record AdminProfile(String name, String email, String riskFlag) {}
interface Customers { Customer get(String id); }

final class MobileBackend {
  private final Customers customers;
  MobileBackend(Customers customers) { this.customers = customers; }
  MobileProfile profile(String id) {
    Customer customer = customers.get(id);
    return new MobileProfile(customer.name());
  }
}

final class AdminBackend {
  private final Customers customers;
  AdminBackend(Customers customers) { this.customers = customers; }
  AdminProfile profile(String id) {
    Customer customer = customers.get(id);
    return new AdminProfile(customer.name(), customer.email(), "review");
  }
}
~~~~

Each backend presents the shape its client needs while relying on the same customer source. Business invariants should remain in shared domain services rather than being copied into every BFF.

## When it helps

Use BFF when client needs genuinely differ, such as a small mobile payload versus a detailed support dashboard.

## Benefits and trade-offs

- Tailors API responses and workflows to the client.
- Teams can change client-specific APIs independently.
- Adds services to deploy, secure, and monitor.
- Duplicated domain logic can drift; keep core rules in shared services.
- Do not create a separate BFF for every screen if one client API is sufficient.

**Repository source:** [backends-for-frontends](https://github.com/iluwatar/java-design-patterns/tree/master/backends-for-frontends).
