---
tags:
  - design-pattern
  - java
  - behavioral
  - mediator
---
# Mediator

## The idea

Mediator centralizes communication between a group of objects. Instead of each object calling all its peers, each object tells the mediator what happened. The mediator decides who should react.

A dialog box is a familiar example: changing one field may enable a button and update a message. Without a mediator, every widget may need direct references to every other widget.

## Java example: coordinating a simple form

~~~~java
interface SubmitButton {
  void setEnabled(boolean enabled);
}

final class FormMediator {
  private final SubmitButton submit;
  private boolean emailValid;
  private boolean passwordValid;

  FormMediator(SubmitButton submit) {
    this.submit = submit;
  }

  void emailChanged(String email) {
    emailValid = email != null && email.contains("@");
    updateSubmitButton();
  }

  void passwordChanged(String password) {
    passwordValid = password != null && password.length() >= 8;
    updateSubmitButton();
  }

  private void updateSubmitButton() {
    submit.setEnabled(emailValid && passwordValid);
  }
}

final class ConsoleButton implements SubmitButton {
  public void setEnabled(boolean enabled) {
    System.out.println("Submit enabled: " + enabled);
  }
}
~~~~

The email and password fields do not need to know about each other. They report changes to the mediator, which owns the interaction rule.

## When it helps

Use Mediator for dialogs, workflow coordination, chat rooms, or tightly connected components whose peer-to-peer references have become difficult to manage.

## Benefits and trade-offs

- Reduces direct dependencies between collaborating objects.
- Keeps an interaction rule in one place and makes it testable.
- The mediator can become a “god object” that knows everything.
- Split mediators by cohesive workflow, and keep domain rules in domain services where appropriate.
- For two objects with one simple interaction, direct communication may be clearer.

Observer broadcasts that something happened; Mediator coordinates what participants should do in response. A mediator may use events internally, but its purpose is coordination.

**Repository source:** [mediator](https://github.com/iluwatar/java-design-patterns/tree/master/mediator).
