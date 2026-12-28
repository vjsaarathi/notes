---
tags:
  - design-pattern
  - java
  - structural
  - dynamic-proxy
---
# Dynamic Proxy

## The idea

A dynamic proxy creates an object at runtime that implements one or more interfaces. Calls to its methods are routed through an invocation handler. The handler can log, check access, measure time, or delegate to a real object.

Java's standard Proxy API creates interface-based proxies; it does not proxy arbitrary concrete classes.

## Java example: logging calls to a service

~~~~java
import java.lang.reflect.Proxy;

interface GreetingService {
  String greet(String name);
}

final class SimpleGreetingService implements GreetingService {
  public String greet(String name) {
    return "Hello, " + name;
  }
}

class Demo {
  public static void main(String[] args) {
    GreetingService real = new SimpleGreetingService();

    GreetingService logged = (GreetingService) Proxy.newProxyInstance(
        GreetingService.class.getClassLoader(),
        new Class<?>[] { GreetingService.class },
        (proxy, method, arguments) -> {
          System.out.println("Calling " + method.getName());
          try {
            return method.invoke(real, arguments);
          } catch (java.lang.reflect.InvocationTargetException e) {
            throw e.getCause(); // Preserve the service's real failure.
          }
        });

    System.out.println(logged.greet("Ari"));
  }
}
~~~~

The caller sees a GreetingService. It does not need to know that the object is a proxy. The invocation handler runs before the real implementation and delegates the call.

## When it helps

Dynamic proxies are useful for generic interface interception, remote-service stubs, metrics, logging, authorization, and test doubles created at runtime.

## Benefits and trade-offs

- One handler can add cross-cutting behavior to many interface implementations.
- The real service can be swapped without changing callers.
- Reflection moves some errors from compile time to runtime.
- JDK dynamic proxies work with interfaces; concrete-class proxying needs a different mechanism.
- InvocationTargetException wrapping and Object methods such as equals/hashCode require deliberate handling.
- For one specific service, an explicit decorator is usually easier to read and debug.

**Repository source:** [dynamic-proxy](https://github.com/iluwatar/java-design-patterns/tree/master/dynamic-proxy).
