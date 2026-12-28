---
tags:
  - design-pattern
  - java
  - web
  - presentation-model
---
# Presentation Model

Represents the state and behavior needed by a UI independently of the actual widgets. The view binds or copies that state into controls.

~~~~java
final class RegistrationPresentation {
  String email="";
  String error="";
  boolean submitEnabled;

  void emailChanged(String value) {
    email=value;
    submitEnabled=value.contains("@");
    error=submitEnabled ? "" : "Enter a valid email";
  }
}
~~~~

Use it when a UI has validation or computed display state that would clutter the view. Benefits: presentation logic is testable and views stay simpler. Pitfalls: do not duplicate the actual domain validation; UI validation is a convenience and the use case must validate again.

**Repository example:** [presentation-model](https://github.com/iluwatar/java-design-patterns/tree/master/presentation-model).

## Give a screen its own state model

A Presentation Model holds screen state and display decisions separately from widgets. It may expose values such as `canSubmit`, a formatted total, and validation messages, making behavior testable without rendering UI:

~~~~java
record CheckoutState(String address, boolean submitting, List<String> errors) {
  boolean canSubmit() { return !submitting && !address.isBlank() && errors.isEmpty(); }
}
~~~~

Use it when interaction state would otherwise clutter a view. Keep durable business invariants in the domain model: disabling a button is not a substitute for validating the request on the server. Avoid mirroring every domain field without a reason. UI frameworks may require observable properties rather than immutable records, so adapt the model to the framework's binding lifecycle.
