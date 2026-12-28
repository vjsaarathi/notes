---
tags:
  - design-pattern
  - java
  - microservices
  - self-registration
---
# Self-Registration

## The idea

A service announces its address and health information to a service registry when it starts. Other services use the registry to discover instances instead of hardcoding network addresses.

## Java example

~~~~java
record ServiceInstance(String name, String host, int port) {}
interface ServiceRegistry {
  void register(ServiceInstance instance);
  void deregister(ServiceInstance instance);
}
final class CatalogService implements AutoCloseable {
  private final ServiceRegistry registry;
  private final ServiceInstance self;

  CatalogService(ServiceRegistry registry, ServiceInstance self) {
    this.registry = registry;
    this.self = self;
  }

  void start() {
    registry.register(self);
  }

  public void close() {
    registry.deregister(self);
  }
}
~~~~

A real registry generally uses leases or heartbeats so an instance that crashes eventually expires. Registration should happen only when the service is ready to receive traffic.

## When it helps

Use self-registration in dynamic deployments where replicas start, stop, and move frequently.

## Benefits and trade-offs

- Avoids hardcoded service addresses.
- New instances can join without manually editing every client.
- Registry availability and stale registrations need management.
- Readiness checks should verify the service can handle work, not just that a process exists.
- Secure registration so unauthorized instances cannot impersonate a service.

**Repository source:** [microservices-self-registration](https://github.com/iluwatar/java-design-patterns/tree/master/microservices-self-registration).
