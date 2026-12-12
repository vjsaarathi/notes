---
tags:
  - design-pattern
  - java
  - web
  - model-view-viewmodel
---
# Model-View-ViewModel (MVVM)

A ViewModel exposes presentation state and commands for a View, often using data binding so the UI reflects state changes.

~~~~java
final class GreetingViewModel {
  private String name="";
  private String greeting="Enter your name";

  void setName(String value){name=value;}
  void greet(){greeting="Hello, "+name;}
  String greeting(){return greeting;}
}
~~~~

Use it when UI state binding and testable presentation logic help, especially in reactive UI frameworks. Benefits: View can remain declarative and the ViewModel can be tested without rendering. Pitfalls: ViewModels can become huge; lifecycle and async updates need care; do not place domain persistence rules in the view model.

**Repository example:** [model-view-viewmodel](https://github.com/iluwatar/java-design-patterns/tree/master/model-view-viewmodel).

## Bind a view to presentation state

Model-View-ViewModel (MVVM) places a ViewModel between the view and application/domain model. It exposes display-ready values and commands; the view binds to them. A `canSave` property can control a button, while a `save` command runs the operation and updates loading/error state.

~~~~java
record ProfileViewModel(String name, boolean saving, String message) {
  boolean canSave() { return !saving && !name.isBlank(); }
}
~~~~

Use MVVM when a UI toolkit supports binding and screens have enough state to benefit from a separate presentation model. Keep ViewModels independent of widgets so tests can exercise state changes. Avoid putting core business invariants only in the ViewModel; validate them in the application/domain layer too. Bindings can hide update timing and create cycles, so keep data flow understandable and perform UI updates on the required thread.
