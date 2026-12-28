---
tags:
  - design-pattern
  - java
  - api-design
  - collecting-parameter
---
# Collecting Parameter

Passes one collector through several operations so each operation adds its findings to the shared result, instead of returning many intermediate collections.

~~~~java
import java.util.*;
record Finding(String message) {}
interface Validator { void validate(String value,List<Finding> into); }
final class NonBlank implements Validator {
  public void validate(String value,List<Finding> into) {
    if(value==null||value.isBlank()) into.add(new Finding("value is blank"));
  }
}
~~~~

Useful when composing validators or analyses that produce many findings. Benefits: one result collection and clear accumulation. Pitfalls: shared mutable state makes ordering and concurrency important; prefer returning immutable lists or streams when that is simpler.

**Repository example:** [collecting-parameter](https://github.com/iluwatar/java-design-patterns/tree/master/collecting-parameter).

## How to use the collector

The `into` argument is the collector. Each validator appends zero or more findings; the caller runs every validator against the same list and can report all problems at once:

~~~~java
List<Finding> findings = new ArrayList<>();
List<Validator> validators = List.of(new NonBlank());
for (Validator validator : validators) validator.validate("  ", findings);
findings.forEach(f -> System.out.println(f.message()));
~~~~

This is useful for form validation, compiler diagnostics, static analysis, and reports assembled from independent checks. It avoids allocating and merging a list for each check and lets the caller control result order. The cost is mutation: use a fresh collector per operation and never share it across concurrent validations. If a check produces one simple result, streams or immutable returned lists communicate ownership more clearly. Use a dedicated result builder instead of a raw list when the collector has several fields or invariants.
