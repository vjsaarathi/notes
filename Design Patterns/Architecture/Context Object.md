---
tags:
  - design-pattern
  - java
  - architecture
  - context-object
---
# Context Object

Groups request-specific information and makes it available to collaborators without passing a long list of unrelated parameters.

~~~~java
record RequestContext(String requestId,String locale,String userId) {}
final class GreetingService {
  String greeting(RequestContext context) {
    return "Hello "+context.userId()+" ("+context.locale()+")";
  }
}
~~~~

Useful for request metadata, localization, and correlation IDs. Benefits: explicit structured context. Pitfalls: a context can become a “god bag” with unrelated mutable state; pass only what a component needs and avoid ambient global context when parameters are clearer.

**Repository example:** [context-object](https://github.com/iluwatar/java-design-patterns/tree/master/context-object).

## What belongs in the context?

A context is a deliberately scoped bundle of information required by one workflow, such as a request ID, locale, authenticated user, or cancellation signal. Pass related values together instead of repeating a long parameter list:

~~~~java
record RequestContext(String requestId, Locale locale) {}
final class GreetingService {
  String greet(RequestContext context, String name) {
    String greeting = context.locale().getLanguage().equals("fr") ? "Bonjour " : "Hello ";
    return greeting + name;
  }
}
~~~~

Create a new context at a clear boundary, such as once per HTTP request, and pass it explicitly. Do not reuse mutable context between requests or user identity can leak. Keep stable dependencies such as databases and service clients in constructor-injected services; putting every dependency into a context turns it into a hidden service locator. Contexts help when values travel together and share a lifetime. If operations use unrelated values, split the context or pass only what each method needs.
