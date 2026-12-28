---
tags:
  - design-pattern
  - java
  - concurrency
  - balking
---
# Balking

**Intent.** Return immediately without doing work when the object's state makes a request invalid or unnecessary. Unlike waiting, balking does not queue work for later.

**Use it for:** duplicate initialization, saving only changed data, or ignoring a command while a resource is busy.

**Benefits:** clear state preconditions and less redundant work. **Pitfalls:** callers must know the request was skipped; checking and acting must be atomic; balking is wrong when the request must eventually happen.

## Java example: save only dirty changes

~~~~java
final class Document {
  private String text = "";
  private boolean dirty;

  synchronized void edit(String newText) {
    text = newText;
    dirty = true;
  }

  synchronized boolean saveIfDirty() {
    if (!dirty) return false; // Balk: nothing to save.
    persist(text);
    dirty = false;
    return true;
  }

  private void persist(String value) {
    System.out.println("Persisting: " + value);
  }
}

class Demo {
  public static void main(String[] args) {
    var doc = new Document();
    System.out.println(doc.saveIfDirty()); // false
    doc.edit("notes");
    System.out.println(doc.saveIfDirty()); // true
    System.out.println(doc.saveIfDirty()); // false
  }
}
~~~~

The synchronized methods make the state check and update atomic. Real persistence can fail: clear dirty only after a successful write. For slow I/O, persist a snapshot outside the lock and track versions to avoid losing concurrent edits.

**Common mistakes:** callers ignore the returned signal; state is cleared before work succeeds; a lock is held around slow remote work; a required retry is silently skipped.

**Repository example:** [balking](https://github.com/iluwatar/java-design-patterns/tree/master/balking).
