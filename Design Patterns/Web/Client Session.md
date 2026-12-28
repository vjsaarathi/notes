---
tags:
  - design-pattern
  - java
  - web
  - client-session
---
# Client Session

Maintains a user's state across multiple stateless HTTP requests, commonly using a session identifier in a cookie and storing data server-side.

~~~~java
record CartItem(String sku,int quantity) {}
final class SessionCart {
  private final java.util.Map<String,java.util.List<CartItem>> carts=new java.util.concurrent.ConcurrentHashMap<>();
  void add(String sessionId,CartItem item) {
    carts.computeIfAbsent(sessionId,k->new java.util.concurrent.CopyOnWriteArrayList<>()).add(item);
  }
}
~~~~

Useful for carts and multi-step workflows. Benefits: continuity across requests. Pitfalls: session fixation, expiry, server memory growth, and load balancing; use secure random identifiers, rotate after login, expire inactive sessions, and avoid storing sensitive data unnecessarily.

**Repository example:** [client-session](https://github.com/iluwatar/java-design-patterns/tree/master/client-session).

## Carry small state across requests

HTTP requests are independent, so applications often store a session identifier in a cookie and keep session data on the server. Later requests send the identifier so the server can retrieve a cart or temporary workflow. Prefer storing a durable cart ID rather than copying an entire database record into session state.

Session identifiers are bearer credentials: protect them with HTTPS, secure unpredictable values, and cookies marked Secure, HttpOnly, and with an appropriate SameSite policy. Rotate IDs after login or privilege changes, expire inactive sessions, and protect state-changing requests from CSRF. Multi-server deployments need shared storage or sticky routing with failover. Sessions improve continuity but consume storage and complicate scaling; do not use them as a general global variable bag.
