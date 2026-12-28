---
tags:
  - design-pattern
  - java
  - behavioral
  - iterator
---
# Iterator

## The idea

Iterator gives a standard way to visit items one at a time without revealing how the collection stores them. Java's Iterable and Iterator interfaces already implement this pattern, which is why a for-each loop can work with lists, sets, and custom collections.

## Java example: traversing a custom countdown

~~~~java
import java.util.Iterator;
import java.util.NoSuchElementException;

final class Countdown implements Iterable<Integer> {
  private final int start;

  Countdown(int start) {
    if (start < 0) throw new IllegalArgumentException("start must be nonnegative");
    this.start = start;
  }

  public Iterator<Integer> iterator() {
    return new Iterator<>() {
      private int next = start;

      public boolean hasNext() {
        return next > 0;
      }

      public Integer next() {
        if (!hasNext()) throw new NoSuchElementException();
        return next--;
      }
    };
  }
}

class Demo {
  public static void main(String[] args) {
    for (int number : new Countdown(3)) {
      System.out.println(number); // 3, then 2, then 1
    }
  }
}
~~~~

The collection controls how iteration advances. The caller only relies on hasNext() and next(), and never sees the internal counter.

## When it helps

Use an iterator for custom trees, paginated data, streams of records, or collections whose storage should remain private. A custom iterator can also represent a lazy traversal that does not build a second collection.

## Benefits and trade-offs

- Separates traversal from storage.
- Allows multiple traversal styles over one data structure.
- Mutation during iteration needs a clear policy; many standard Java iterators are fail-fast.
- Iterators over files or database cursors may own resources and need closing.
- For ordinary collections, use the Java collection API instead of inventing another iterator contract.

**Repository source:** [iterator](https://github.com/iluwatar/java-design-patterns/tree/master/iterator).
