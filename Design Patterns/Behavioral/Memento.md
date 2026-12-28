---
tags:
  - design-pattern
  - java
  - behavioral
  - memento
---
# Memento

## The idea

Memento captures a snapshot of an object's state so it can later be restored without exposing the object's internal representation. A text editor can save snapshots before edits and use them to implement undo.

The object being saved is sometimes called the **originator**. The saved snapshot is the **memento**. A history object may keep mementos and decide when to restore one.

## Java example: editor snapshots and undo

~~~~java
import java.util.ArrayDeque;
import java.util.Deque;

record EditorSnapshot(String text, int cursor) {}

final class Editor {
  private String text = "";
  private int cursor = 0;

  void insert(String value) {
    text = text.substring(0, cursor) + value + text.substring(cursor);
    cursor += value.length();
  }

  EditorSnapshot save() {
    return new EditorSnapshot(text, cursor);
  }

  void restore(EditorSnapshot snapshot) {
    text = snapshot.text();
    cursor = snapshot.cursor();
  }

  String contents() { return text; }
}

final class EditorHistory {
  private final Deque<EditorSnapshot> snapshots = new ArrayDeque<>();
  void remember(Editor editor) { snapshots.push(editor.save()); }
  void undo(Editor editor) {
    if (!snapshots.isEmpty()) editor.restore(snapshots.pop());
  }
}

class Demo {
  public static void main(String[] args) {
    Editor editor = new Editor();
    EditorHistory history = new EditorHistory();

    history.remember(editor);
    editor.insert("Hello");
    history.remember(editor);
    editor.insert(" world");

    history.undo(editor);
    System.out.println(editor.contents()); // Hello
  }
}
~~~~

EditorSnapshot is immutable, so later edits cannot change an earlier saved state. The history stores snapshots but cannot edit the Editor's private fields directly.

## When it helps

Use Memento for undo/redo, checkpoints, draft restoration, or rollback within one process.

## Benefits and trade-offs

- Restores prior state without exposing internal fields.
- Keeps snapshot data explicit and easy to test.
- A long history can consume substantial memory; cap it or store deltas.
- State formats may change as the model evolves; consider versioning persistent snapshots.
- In distributed workflows, a snapshot alone does not reverse external side effects.

**Repository source:** [memento](https://github.com/iluwatar/java-design-patterns/tree/master/memento).
