---
tags:
  - design-pattern
  - java
  - concurrency
  - immutable
---
# Immutable Object

An immutable object cannot change its observable state after construction. Use this for values, configuration snapshots, messages sent between threads, and cache keys. Immutability simplifies sharing and makes hash keys stable.

Final references alone do not make referenced collections immutable. Copy mutable inputs and do not expose internal mutable objects.

~~~~java
import java.util.List;
import java.util.ArrayList;

record Playlist(String name, List<String> tracks) {
  Playlist {
    if (name == null || name.isBlank()) throw new IllegalArgumentException("name");
    tracks = List.copyOf(tracks);
  }

  Playlist withTrack(String track) {
    var updated = new ArrayList<>(tracks);
    updated.add(track);
    return new Playlist(name, updated);
  }
}
~~~~

Records generate final fields, but the constructor still needs to protect collection state. The withTrack method returns a new value instead of mutating the existing one.

Pitfalls: an unmodifiable view may still wrap changing data; nested objects may remain mutable; copying very large graphs can be expensive.

**Repository example:** [immutable](https://github.com/iluwatar/java-design-patterns/tree/master/immutable).

**Common uses:** Use immutable values for messages between threads, configuration snapshots, and reliable map keys.


## Make the whole object immutable

An immutable object has no observable state changes after construction. Use private final fields, validate inputs, expose no mutators, and defensively copy mutable inputs and outputs:

~~~~java
final class Tags {
  private final List<String> values;
  Tags(List<String> values) { this.values = List.copyOf(values); }
  List<String> values() { return values; }
}
~~~~

Immutability makes sharing across threads safer and simplifies caching, equality, and reasoning. It is shallow: if a list contains mutable elements, those elements can still change. Use immutable elements or copy them too. Updates create new values, which can allocate more but make state changes clear. Prefer immutable messages and value objects; a builder is useful during construction when many optional fields exist.
