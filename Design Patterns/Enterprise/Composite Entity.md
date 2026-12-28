---
tags:
  - design-pattern
  - java
  - enterprise
  - composite-entity
---
# Composite Entity

Treats a group of related persistent objects as one coarse-grained entity for clients, reducing fine-grained calls and coordinating related state.

~~~~java
record Address(String city,String postalCode) {}
final class CustomerProfile {
  private String name;
  private Address address;
  CustomerProfile(String n,Address a){name=n;address=a;}
  void changeAddress(Address next){address=next;}
  String summary(){return name+" — "+address.city();}
}
~~~~

Useful in enterprise systems where callers should manage a related object graph together. Benefits: fewer chatty interactions and a clear aggregate boundary. Pitfalls: coarse objects can load too much and obscure independent lifecycles; modern ORM aggregates often cover this need.

**Repository example:** [composite-entity](https://github.com/iluwatar/java-design-patterns/tree/master/composite-entity).

## Group objects that share a lifecycle

Composite Entity models a coarse-grained object coordinating finer-grained objects, often to reduce remote calls. An `Order` may contain line items and shipment details so one request loads a coherent unit.

Use it when the group is commonly read or changed together and has a clear owner. Define whether child objects can exist alone and what deletion means. A huge composite can load too much, create contention, and make independent updates difficult. For current systems, an aggregate boundary may express ownership, while a DTO or query projection may be better for a read-only screen. Do not combine unrelated data just to reduce calls without measuring the consequences.
