---
tags:
  - design-pattern
  - java
  - structural
  - bridge
---
# Bridge

## The idea

Bridge separates **what an object does** from **how it does it**, so both sides can vary independently. If alerts can be sent by email or SMS, inheritance might lead to EmailWarning, SmsWarning, EmailReminder, SmsReminder, and more. Bridge keeps alert types and delivery methods separate.

## Java example

~~~~java
interface Sender {
  void send(String recipient, String message);
}
final class EmailSender implements Sender {
  public void send(String to, String text) {
    System.out.println("Email to " + to + ": " + text);
  }
}
final class SmsSender implements Sender {
  public void send(String to, String text) {
    System.out.println("SMS to " + to + ": " + text);
  }
}
abstract class Alert {
  private final Sender sender;
  Alert(Sender sender) { this.sender = sender; }
  protected void deliver(String to, String text) { sender.send(to, text); }
  abstract void notify(String recipient);
}
final class SecurityAlert extends Alert {
  SecurityAlert(Sender sender) { super(sender); }
  void notify(String to) { deliver(to, "A new sign-in was detected."); }
}
final class ReminderAlert extends Alert {
  ReminderAlert(Sender sender) { super(sender); }
  void notify(String to) { deliver(to, "Your appointment is tomorrow."); }
}
class Demo {
  public static void main(String[] args) {
    Alert alert = new SecurityAlert(new SmsSender());
    alert.notify("+1-555-0100");
    Alert reminder = new ReminderAlert(new EmailSender());
    reminder.notify("ana@example.test");
  }
}
~~~~

Alert is the abstraction; Sender is the implementation. Either side can get another implementation without a subclass for every pair.

## When it helps

Use Bridge when two dimensions are expected to change separately: shapes and renderers, reports and output formats, or notifications and transports.

## Benefits and trade-offs

- Avoids a subclass for every combination.
- Lets an implementation be replaced through composition.
- Adds indirection that may be needless when only one dimension varies.
- Adapter translates an existing incompatible interface; Bridge is a structure planned so two dimensions evolve independently.

**Repository source:** [bridge](https://github.com/iluwatar/java-design-patterns/tree/master/bridge).
