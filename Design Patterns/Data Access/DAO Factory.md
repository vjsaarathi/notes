---
tags:
  - design-pattern
  - java
  - data-access
  - dao-factory
---
# DAO Factory

Combines a factory with data access objects so an application can obtain persistence interfaces without depending on a specific storage implementation.

~~~~java
interface CustomerDao { String findName(long id); }
interface DaoFactory { CustomerDao customers(); }
final class MemoryFactory implements DaoFactory {
  private final CustomerDao dao=id -> "customer-"+id;
  public CustomerDao customers(){return dao;}
}
~~~~

Useful when an application supports multiple storage backends or test doubles. Benefits: backend selection is localized. Pitfalls: a factory hierarchy can duplicate configuration; dependency injection often replaces this pattern more simply.

**Repository example:** [dao-factory](https://github.com/iluwatar/java-design-patterns/tree/master/dao-factory).

## Select a DAO implementation

A DAO Factory creates the correct data access object for an environment. Production might use JDBC, while a test supplies an in-memory implementation. Services depend on the DAO contract:

~~~~java
interface CustomerDao { Optional<Customer> find(long id); }
interface DaoFactory { CustomerDao customers(); }
final class CustomerService {
  private final CustomerDao customers;
  CustomerService(DaoFactory factory) { customers = factory.customers(); }
}
~~~~

This centralizes data-source selection and supports testing without a real database. Prefer creating a configured factory at application startup and injecting the DAO, rather than calling a global factory in every method. Large switch-based factories become hard to extend; dependency injection can be simpler. The factory should create compatible components, not hide transaction boundaries or connection lifecycle.
