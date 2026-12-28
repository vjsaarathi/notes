---
tags:
  - design-pattern
  - java
  - concurrency
  - double-checked-locking
---
# Double-Checked Locking

Lazily initializes a shared instance once, while avoiding a lock on every later read. In Java the field must be volatile for safe publication. Prefer dependency injection or the initialization-on-demand holder idiom unless this optimization is needed.

~~~~java
final class ExpensiveService {
  private static volatile ExpensiveService instance;
  private ExpensiveService() {}

  static ExpensiveService getInstance() {
    var current = instance;       // Fast path after initialization.
    if (current == null) {
      synchronized (ExpensiveService.class) {
        current = instance;       // Another thread may have initialized it.
        if (current == null) {
          current = new ExpensiveService();
          instance = current;
        }
      }
    }
    return current;
  }
}
~~~~

The outer check avoids synchronization after construction. The inner check prevents a second construction after waiting for the lock. Without volatile, a thread might observe a reference before construction is safely visible. Do not hand-roll this for ordinary objects.

**Repository example:** [double-checked-locking](https://github.com/iluwatar/java-design-patterns/tree/master/double-checked-locking).

**Common uses:** Use it only for genuinely expensive lazy initialization that must be shared safely across threads.


## Why both checks are needed

The first null check avoids taking a lock on every read after initialization. The second check, performed after acquiring the lock, prevents two threads that both saw `null` from constructing separate instances. In Java, the field must be `volatile` for safe publication:

~~~~java
final class Settings {
  private static volatile Settings instance;
  private Settings() {}
  static Settings get() {
    if (instance == null) {
      synchronized (Settings.class) {
        if (instance == null) instance = new Settings();
      }
    }
    return instance;
  }
}
~~~~

Use this only when lazy initialization and a measured need to avoid synchronization justify the complexity. The initialization-on-demand holder idiom or an enum singleton is usually simpler. Never remove `volatile`: without it, another thread could observe a reference before construction is safely visible.
