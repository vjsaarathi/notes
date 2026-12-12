---
tags:
  - design-pattern
  - java
  - architecture
  - layered-architecture
---
# Layered Architecture

## The idea

Layered Architecture groups code by responsibility and lets a request move through those layers. A common arrangement is presentation → application/service → domain → persistence. Each layer should have a clear purpose and a deliberate dependency direction.

## Java example

~~~~java
record User(long id, String name) {}
interface UserRepository {
  User find(long id);
}
final class UserService {
  private final UserRepository users;
  UserService(UserRepository users) { this.users = users; }
  String displayName(long id) {
    User user = users.find(id);
    return user == null ? "Unknown user" : user.name();
  }
}
final class UserController {
  private final UserService service;
  UserController(UserService service) { this.service = service; }
  String page(long id) {
    return "<h1>" + service.displayName(id) + "</h1>";
  }
}
~~~~

The controller handles presentation, the service coordinates the use case, and the repository hides persistence. A real application may have additional domain and infrastructure types.

## When it helps

Use layers when an application has enough complexity that separating UI, use cases, domain rules, and storage makes each part easier to change and test.

## Benefits and trade-offs

- Responsibilities are easier to locate and assign.
- A database implementation can change behind a repository interface.
- Layers can become pass-through boilerplate if every call merely forwards data.
- Strict layering may add latency or complexity in distributed systems.
- Define dependency rules; arbitrary cross-layer calls defeat the separation.

**Repository source:** [layered-architecture](https://github.com/iluwatar/java-design-patterns/tree/master/layered-architecture).
