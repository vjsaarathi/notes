---
tags:
  - design-pattern
  - java
  - resilience
  - health-check
---
# Health Check

Exposes whether a component or service is able to serve work. Readiness asks whether it should receive traffic; liveness asks whether it should be restarted.

~~~~java
record Health(boolean ready,String detail) {}
interface DatabaseProbe { boolean canQuery(); }
final class HealthEndpoint {
  private final DatabaseProbe database;
  HealthEndpoint(DatabaseProbe d){database=d;}
  Health readiness() {
    return database.canQuery()
        ? new Health(true,"ready")
        : new Health(false,"database unavailable");
  }
}
~~~~

Useful for orchestration and monitoring. Benefits: unhealthy instances can be removed from traffic quickly. Pitfalls: probes that are too expensive amplify outages; liveness should not fail merely because a downstream service is temporarily unavailable; avoid exposing sensitive internal details publicly.

**Repository example:** [health-check](https://github.com/iluwatar/java-design-patterns/tree/master/health-check).

## Separate liveness from readiness

Liveness asks whether the process should be restarted; readiness asks whether it can receive useful traffic. A process can be alive while starting or temporarily unable to serve because a required dependency is down:

~~~~java
record Health(boolean ready, String reason) {}
Health readiness(Database db) {
  return db.isAvailable() ? new Health(true, "ready")
                          : new Health(false, "database unavailable");
}
~~~~

Keep probes quick and side-effect free. Do not make liveness depend on every downstream service, which can trigger restart storms during a shared outage. Readiness may check critical dependencies with short timeouts. Avoid exposing credentials or sensitive internals publicly. Health status complements logs, metrics, and tracing rather than replacing them.
