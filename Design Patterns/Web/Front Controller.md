---
tags:
  - design-pattern
  - java
  - web
  - front-controller
---
# Front Controller

Routes all incoming requests through one central entry point, where shared concerns such as authentication, logging, and dispatch can run consistently.

~~~~java
record WebRequest(String path,String user) {}
record WebResponse(int status,String body) {}
interface Handler { WebResponse handle(WebRequest request); }
final class FrontController {
  private final java.util.Map<String,Handler> routes;
  FrontController(java.util.Map<String,Handler> routes){this.routes=Map.copyOf(routes);}
  WebResponse dispatch(WebRequest r) {
    if(r.user()==null) return new WebResponse(401,"login required");
    Handler h=routes.get(r.path());
    return h==null ? new WebResponse(404,"not found") : h.handle(r);
  }
}
~~~~

Framework routers commonly provide this pattern. Benefits: consistent cross-cutting handling and one dispatch boundary. Pitfalls: central controller can become a god object; keep route handlers small and shared policies in middleware/interceptors.

**Repository example:** [front-controller](https://github.com/iluwatar/java-design-patterns/tree/master/front-controller).

**Common uses:** Use it when an application needs one consistent entry point for routing and shared request policies.


## Request flow

A front controller centralizes web request entry. It can normalize paths, create request context, authenticate, dispatch to a handler, and map errors to responses. Framework routers often provide this role. A conceptual dispatcher is:

~~~~java
Map<String, Handler> routes = Map.of("/health", request -> "OK");
String dispatch(String path) {
  Handler handler = routes.get(path);
  return handler == null ? "404 Not Found" : handler.handle(path);
}
~~~~

Use one when request-wide behavior must be consistent. Keep endpoint business rules in the selected handler; a front controller containing every route becomes a giant conditional. Define route matching and authentication order. In a mature framework, use its routing and middleware rather than building a competing dispatcher.
