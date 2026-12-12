---
tags:
  - design-pattern
  - java
  - resilience
  - fallback
---
# Fallback

Returns a safe alternative when a dependency fails or exceeds a deadline. The fallback can be cached data, a default, or a reduced feature.

~~~~java
interface Recommendations { java.util.List<String> topPicks(String user); }
final class HomePage {
  private final Recommendations remote;
  HomePage(Recommendations r){remote=r;}
  java.util.List<String> recommendations(String user) {
    try { return remote.topPicks(user); }
    catch(RuntimeException unavailable) {
      return java.util.List.of("Popular item A","Popular item B");
    }
  }
}
~~~~

Use only when the fallback is truthful and useful. Pitfalls: stale results may mislead; broad catches can hide programming bugs; fallback loops may call the same failing dependency. Pair with timeouts and observability, and make degraded behavior visible where appropriate.

**Repository example:** [fallback](https://github.com/iluwatar/java-design-patterns/tree/master/fallback).
**Benefit:** Benefit: a useful reduced response can preserve part of the experience during a dependency outage.


## Choose a safe substitute

A fallback provides a reduced but useful response when the preferred operation fails. A recommendation service may use a small cached list, or a dashboard may mark one panel unavailable while displaying others. The substitute must preserve correctness and user trust:

~~~~java
List<Product> recommendations(String userId) {
  try { return remote.recommendations(userId); }
  catch (TimeoutException ex) { return popularProducts; }
}
~~~~

Use fallbacks for optional features where stale or reduced data is acceptable. Never fake success for payments or authorization. Record when the fallback is used, cap staleness, and avoid a fallback that calls the same failing dependency. A fallback keeps partial service useful but can hide outages if it is not observable.
