---
tags:
  - design-pattern
  - java
  - mute-idiom
---
# Mute Idiom

Intentionally suppresses a non-critical exception when failure does not affect the main operation. Suppression must be narrow and documented.

~~~~java
static void closeQuietly(AutoCloseable resource) {
  try { resource.close(); }
  catch (Exception ignored) {
    // Cleanup is best-effort here; report through logging/metrics in real code.
  }
}
~~~~

Useful for best-effort cleanup or optional telemetry. Benefits: nonessential failures do not interrupt the main path. Pitfalls: broad silent catches hide defects and data loss. Prefer try-with-resources and suppressed exceptions for ordinary resource handling; never mute business or security failures casually.

**Repository example:** [mute-idiom](https://github.com/iluwatar/java-design-patterns/tree/master/mute-idiom).

## Make “do nothing” a real implementation

The Mute Idiom replaces an optional operation with a no-op implementation, so callers need not branch on null. A library can receive either a real audit logger or a silent logger:

~~~~java
interface AuditLog { void record(String event); }
final class SilentAuditLog implements AuditLog {
  public void record(String event) { }
}
~~~~

This is related to Null Object: the caller always has a usable collaborator, but its behavior is intentionally muted. Use it for optional diagnostics or notifications where silence is valid. Do not mute required persistence, payment, or authorization failures; silent failure hides correctness problems. Name the implementation clearly and provide configuration or metrics if operators need to know output is disabled.
