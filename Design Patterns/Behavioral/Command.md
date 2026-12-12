---
tags:
  - design-pattern
  - java
  - behavioral
  - command
---
# Command

## The idea

Command turns a request into an object. The caller asks a command to perform an action instead of directly calling the object that does the work. Because the action is an object, it can be queued, logged, retried, or undone.

The roles are **invoker** (starts the action), **command** (represents it), and **receiver** (does the work).

## Java example: an undoable light switch

~~~~java
interface Command {
  void execute();
  void undo();
}
final class Light {
  private boolean on;
  void turnOn() { on = true; }
  void turnOff() { on = false; }
  boolean isOn() { return on; }
}
final class TurnOn implements Command {
  private final Light light;
  TurnOn(Light light) { this.light = light; }
  public void execute() { light.turnOn(); }
  public void undo() { light.turnOff(); }
}
final class TurnOff implements Command {
  private final Light light;
  TurnOff(Light light) { this.light = light; }
  public void execute() { light.turnOff(); }
  public void undo() { light.turnOn(); }
}
final class Remote {
  private Command last;
  void press(Command command) { command.execute(); last = command; }
  void undo() {
    if (last != null) { last.undo(); last = null; }
  }
}
class Demo {
  public static void main(String[] args) {
    Light light = new Light();
    Remote remote = new Remote();
    remote.press(new TurnOn(light));
    System.out.println(light.isOn()); // true
    remote.undo();
    System.out.println(light.isOn()); // false
  }
}
~~~~

Remote is the invoker; it does not know how a light works. The command holds the receiver. For several undo steps, keep a stack of commands and make each command record enough previous state.

## When it helps

Command fits UI actions, job queues, scheduled tasks, transaction logs, macro recording, and undo/redo systems.

## Benefits and trade-offs

- Requesters do not depend on receiver details.
- Actions can be delayed, queued, audited, or composed.
- Undo works when the command records the state needed to reverse itself.
- A class per action can be verbose; lambdas work for short one-off actions.
- Retrying a non-idempotent command can duplicate effects. Prevent duplicates or make the operation idempotent.

Undo is not always the exact opposite of an action, especially when external systems are involved.

**Repository source:** [command](https://github.com/iluwatar/java-design-patterns/tree/master/command).
