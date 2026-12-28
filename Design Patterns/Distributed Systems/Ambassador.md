---
tags:
  - design-pattern
  - java
  - distributed-systems
  - ambassador
---
# Ambassador

**Intent:** place a helper or proxy beside a client to handle common remote-call concerns such as logging, routing, latency measurement, or security. This is often an out-of-process sidecar in distributed systems.

**Use cases:** legacy clients that cannot easily be changed, repeated network policies, protocol adaptation. **Benefits:** shared connectivity concerns stay out of business logic. **Pitfalls:** adds another network hop and deployment component; it cannot infer domain meaning and may become a new failure point.

~~~~java
interface WeatherClient { int temperature(String city); }
final class RemoteWeatherClient implements WeatherClient {
  public int temperature(String city) {
    // Real implementation would call the remote API.
    return 18;
  }
}
final class MonitoringAmbassador implements WeatherClient {
  private final WeatherClient next;
  MonitoringAmbassador(WeatherClient next) { this.next=next; }

  public int temperature(String city) {
    long start=System.nanoTime();
    try { return next.temperature(city); }
    finally {
      long millis=(System.nanoTime()-start)/1_000_000;
      System.out.println("weather lookup took "+millis+"ms");
    }
  }
}
~~~~

Composition makes the helper easy to replace in tests. Add timeouts and explicit error mapping at the remote boundary; logging alone does not make a call resilient.

**Repository example:** [ambassador](https://github.com/iluwatar/java-design-patterns/tree/master/ambassador).
