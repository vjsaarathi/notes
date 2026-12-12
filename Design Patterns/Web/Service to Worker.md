---
tags:
  - design-pattern
  - java
  - web
  - service-to-worker
---
# Service to Worker

Combines request dispatch with a worker/service that performs the use case, then returns a result for rendering. It separates request control flow from business processing.

~~~~java
record SearchResult(java.util.List<String> items) {}
interface SearchService { SearchResult search(String term); }
final class SearchWorker {
  private final SearchService service;
  SearchWorker(SearchService s){service=s;}
  SearchResult execute(String requestTerm){return service.search(requestTerm);}
}
final class SearchController {
  private final SearchWorker worker;
  SearchController(SearchWorker w){worker=w;}
  SearchResult handle(String term){return worker.execute(term);}
}
~~~~

Useful in web applications with multiple request types and reusable services. Benefits: controller stays focused on input/output. Pitfalls: adding a dispatcher/worker for every trivial route can be ceremony; do not let the worker become a service locator that hides dependencies.

**Repository example:** [service-to-worker](https://github.com/iluwatar/java-design-patterns/tree/master/service-to-worker).

## Separate dispatch from use-case work

Service to Worker combines a front controller that receives and dispatches requests with worker objects that perform each use case. The front controller handles common request entry; workers own action-specific work. A worker such as `PlaceOrderHandler` can accept a request DTO and call application services.

Keep workers independent of servlet or HTTP details by translating input at the boundary. Return explicit outcomes so the front layer can map success, validation failure, and unexpected failure to responses. Use this structure when there are multiple actions and common routing behavior. Workers can also be reused by a command line or message consumer. Avoid having every worker duplicate authentication and error mapping; keep cross-cutting behavior in the front layer or filters.
