---
tags:
  - design-pattern
  - java
  - resilience
  - rate-limiting-pattern
---
# Rate Limiting Pattern

Allows only a configured number of requests in a time period or at a configured rate. The goal is to protect capacity and enforce fair usage.

~~~~java
import java.time.*;
final class FixedWindowLimiter {
  private final int limit;
  private Instant start=Instant.now();
  private int used;
  FixedWindowLimiter(int limit){this.limit=limit;}
  synchronized boolean allow() {
    Instant now=Instant.now();
    if(Duration.between(start,now).toSeconds()>=1){start=now;used=0;}
    return ++used<=limit;
  }
}
~~~~

This simple fixed window allows boundary bursts; token bucket or sliding window may fit better. For multiple service instances, coordinate counters centrally. Return a clear rejection and avoid unbounded per-client state.

**Repository example:** [rate-limiting-pattern](https://github.com/iluwatar/java-design-patterns/tree/master/rate-limiting-pattern).

**Common uses:** Use it to enforce request quotas or protect a service from traffic spikes.


## Limit request frequency

A rate limiter allows only a configured amount of work over time. A token bucket refills tokens steadily and spends one per request, allowing short bursts while bounding sustained traffic. Limits can be per user, API key, IP address, or service:

~~~~java
if (!limiter.tryAcquire(accountId)) return tooManyRequests();
return handleRequest();
~~~~

Use limits to protect capacity, enforce quotas, or reduce abuse. Return a clear rejection (often HTTP 429) and a retry hint when possible. Decide whether counters are shared across server instances; per-process limits multiply as the fleet scales. Resolve client identity carefully behind proxies. Poorly chosen limits reject legitimate bursts. Rate limiting rejects over-quota requests; throttling may delay or queue admitted work.
