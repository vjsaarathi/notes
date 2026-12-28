---
tags:
  - introduction
  - design-pattern
  - oo-programming
  - java
  - introduction-to-design-patterns
---
# Introduction to Design Patterns

A design pattern is a named, reusable way to approach a problem that appears often in software design. It is not a finished piece of code to copy. It is a shared explanation of a problem, a possible structure, and the trade-offs that structure brings.

Patterns are useful because they give developers a common vocabulary. Saying “use an Adapter” quickly communicates that one interface needs to be translated into another. A pattern can also remind us of a solution that has worked in similar situations.

## The main parts of a pattern

1. **Name:** a short label that helps people discuss the idea.
2. **Problem:** the situation where the pattern may help.
3. **Structure:** the roles or objects involved and how they work together.
4. **Consequences:** the benefits, costs, and cases where the pattern may not fit.

## Common categories

- **Creational patterns** focus on how objects are created. Examples: Builder, Factory Method, Prototype.
- **Structural patterns** focus on how objects and classes are connected. Examples: Adapter, Composite, Decorator.
- **Behavioral patterns** focus on responsibilities and communication between objects. Examples: Strategy, Observer, Command.
- The repository also includes patterns for concurrency, architecture, persistence, messaging, resilience, and application design.

## How to choose a pattern

Start by explaining the problem in plain language. Then ask:

- Is this problem occurring now, or am I guessing that it may occur later?
- Could a simple function, constructor, collection, or conditional solve it clearly?
- Which part should be easy to change?
- What extra classes, state, or indirection does the pattern add?
- How will we test the behavior and handle failure?

Patterns are tools, not a checklist. Start with the simplest design that meets today's needs, then introduce a pattern when a real change or repeated problem makes its structure valuable. This keeps code easier to learn and maintain.

## Study notes

- [[Repository Catalog]] links to every pattern folder in the [Java Design Patterns repository](https://github.com/iluwatar/java-design-patterns).
- [[GoF Patterns - Beginner Workbook]] introduces the classic Gang of Four patterns with Java examples.
- Existing detailed structural notes: [[Adapter pattern]], [[Composite Pattern]], and [[Facade pattern]].

For each pattern, read the short explanation first, then trace the Java example from the client to the objects doing the work. Pay attention to when state changes, who owns dependencies, and what happens when something fails.
