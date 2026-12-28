---
tags:
  - design-pattern
  - java
  - architecture
  - hexagonal-architecture
---
# Hexagonal Architecture (Ports and Adapters)

## The idea

Hexagonal Architecture keeps the application core independent from outside technologies. The core defines **ports** (interfaces for what it needs or offers); **adapters** connect web requests, databases, message brokers, and tests to those ports.

The “hexagon” is only a diagram metaphor. It does not mean the application must have exactly six interfaces.

## Java example

~~~~java
record Todo(String id, String text) {}
interface TodoStore { void save(Todo todo); } // Driven port

final class AddTodo {
  private final TodoStore store;
  AddTodo(TodoStore store) { this.store = store; }

  Todo execute(String text) {
    if (text == null || text.isBlank()) throw new IllegalArgumentException();
    Todo todo = new Todo(java.util.UUID.randomUUID().toString(), text);
    store.save(todo);
    return todo;
  }
}

final class MemoryTodoStore implements TodoStore {
  private final java.util.Map<String, Todo> data = new java.util.HashMap<>();
  public void save(Todo todo) { data.put(todo.id(), todo); }
}
~~~~

A controller or command-line handler can call AddTodo through a driving adapter. MemoryTodoStore is one driven adapter; a database implementation could replace it.

## When it helps

Use it when core behavior should be testable through different entry points or with replaceable infrastructure.

## Benefits and trade-offs

- Core logic does not import framework or persistence types.
- Adapters are replaceable and can be tested at their boundary.
- Too many tiny ports can make simple code hard to navigate.
- Keep ports meaningful to the application; do not mirror every technical method.
- Test both the core use case and the adapter that talks to the real technology.

**Repository source:** [hexagonal-architecture](https://github.com/iluwatar/java-design-patterns/tree/master/hexagonal-architecture).
