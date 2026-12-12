---
tags:
  - design-pattern
  - java
  - data-processing
  - pipeline
---
# Pipeline

Passes data through ordered stages, each transforming or validating it before the next stage receives it.

~~~~java
import java.util.function.UnaryOperator;
UnaryOperator<String> trim=String::trim;
UnaryOperator<String> normalize=String::toLowerCase;
UnaryOperator<String> prefix=s -> "user:"+s;
String key=trim.andThen(normalize).andThen(prefix).apply("  Ana ");
~~~~

Useful for request processing, data import, and transformations. Benefits: stages are small and replaceable. Pitfalls: ordering matters, failures need a policy, and too many stages can make control flow hard to trace.

**Repository example:** [pipeline](https://github.com/iluwatar/java-design-patterns/tree/master/pipeline).

## Pass data through ordered stages

A pipeline is a sequence of stages, each receiving input, transforming or checking it, and passing output to the next stage. A CSV import might parse rows, validate, normalize, then persist them. Define each stage's contract so it can be tested independently:

~~~~java
List<String> result = List.of("  ALICE ", " Bob ").stream()
    .map(String::trim).map(String::toLowerCase).toList();
~~~~

Use a pipeline when work has meaningful ordered steps, should be reused, or needs instrumentation between stages. Decide how errors behave: stop, collect diagnostics, or send rejected data aside. Too many tiny stages obscure simple logic. Java Streams are lazy until a terminal operation; other pipelines may be eager or asynchronous. Collection Pipeline emphasizes functional operations over collections, while Pipeline describes staged processing more generally.
