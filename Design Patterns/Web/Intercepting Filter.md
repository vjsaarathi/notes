---
tags:
  - design-pattern
  - java
  - web
  - intercepting-filter
---
# Intercepting Filter

Runs a chain of filters before or after a request reaches its handler. Common filters perform authentication, logging, or input normalization.

~~~~java
interface Filter { boolean allow(String request); }
final class NonEmptyFilter implements Filter {
  public boolean allow(String r){return r!=null&&!r.isBlank();}
}
final class AuthFilter implements Filter {
  public boolean allow(String r){return r.startsWith("user:");}
}
boolean allowed=java.util.List.<Filter>of(new NonEmptyFilter(),new AuthFilter())
    .stream().allMatch(f -> f.allow("user:/orders"));
~~~~

Benefits: shared request policy is separated from endpoint logic. Pitfalls: filter ordering changes behavior; keep responses and error handling consistent; do not assume a filter replaces authorization in the service layer.

**Repository example:** [intercepting-filter](https://github.com/iluwatar/java-design-patterns/tree/master/intercepting-filter).

**Common uses:** Use it for cross-cutting request checks such as authentication, logging, and input normalization.


## Filters form a request chain

A filter performs reusable work before or after the next component, such as logging, authentication, compression, or response headers. A chain lets each filter decide whether to continue:

~~~~java
interface Filter { void doFilter(Request request, Chain next); }
final class AuthFilter implements Filter {
  public void doFilter(Request r, Chain next) {
    if (r.user() == null) r.deny(); else next.proceed(r);
  }
}
~~~~

Register filters in a documented order because order changes behavior. Ensure cleanup runs in `finally` when a filter sets thread-local context or opens a resource. Filters suit concerns shared by many handlers; do not hide business rules in generic filters. Prefer framework-provided hooks so errors and asynchronous requests are handled correctly.
