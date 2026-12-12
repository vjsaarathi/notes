---
tags:
  - design-pattern
  - java
  - web
  - server-session
---
# Server Session

Stores session data on the server and gives the client an opaque session identifier. It avoids putting all state in a client cookie.

~~~~java
import java.util.concurrent.*;
record Session(String userId,long expiresAt) {}
final class Sessions {
  private final ConcurrentMap<String,Session> values=new ConcurrentHashMap<>();
  String create(Session session) {
    String token=java.util.UUID.randomUUID().toString();
    values.put(token,session);
    return token;
  }
  Session find(String token){return values.get(token);}
}
~~~~

Useful for authenticated web sessions and multi-step flows. Benefits: server controls sensitive state. Pitfalls: secure cookie flags, token rotation, expiry, CSRF defenses, and distributed storage are essential. Store only what is needed and revoke sessions on logout.

**Repository example:** [server-session](https://github.com/iluwatar/java-design-patterns/tree/master/server-session).

## Server owns the session state

The server-session pattern stores conversational state on the server and gives the browser a token that identifies it. On each request, the application validates the token, retrieves the session, checks authorization, performs work, and refreshes or expires session state. A shopping cart can store a cart ID in the session while durable cart data remains in a database.

Server-side storage makes protected values harder for a user to edit, but a stolen token can impersonate its owner. Use HTTPS, rotate identifiers after login, set secure cookie attributes, limit lifetime, and invalidate on logout. Keep session data small and do not store critical durable business state only in memory; restart or server switching could lose it.
