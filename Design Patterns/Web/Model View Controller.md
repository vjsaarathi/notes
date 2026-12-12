---
tags:
  - design-pattern
  - java
  - web
  - model-view-controller
---
# Model-View-Controller (MVC)

Separates application data/rules (Model), presentation (View), and input/routing (Controller). A controller interprets user actions, updates or queries the model, and selects a view.

~~~~java
record CounterModel(int value) {
  CounterModel increment(){return new CounterModel(value+1);}
}
final class CounterController {
  private CounterModel model=new CounterModel(0);
  void click(){model=model.increment();}
  String view(){return "<p>Count: "+model.value()+"</p>";}
}
~~~~

MVC is a family of implementations, not one fixed event flow. Benefits: clearer separation and independent testing. Pitfalls: a “model” that contains UI state and database concerns, or controllers that grow into business logic. Keep business rules outside rendering code.

**Repository example:** [model-view-controller](https://github.com/iluwatar/java-design-patterns/tree/master/model-view-controller).

**Common uses:** Use it to separate user input handling, application state, and presentation in an interactive application.


## A request from start to finish

Imagine a user clicks “add one.” The controller receives that action, asks the model to perform the domain operation, then gives the view the new state to render. In a web application the controller might be an HTTP endpoint and the view an HTML template; in a desktop app they may be event handlers and widgets. The tiny example keeps a model and controller together for readability, but a production model should not know about HTML.

## Use it when

MVC helps when an application has several screens or input paths and business rules should be testable without launching the UI. Test the model with unit tests, controller decisions with request tests, and rendering with view tests. Form fields and screen navigation state can live in presentation models, while rules such as “an order cannot be paid twice” belong in the domain or application layer.

## Trade-offs

Separation makes change easier but adds classes and data flow. A controller that calculates prices, queries SQL, formats HTML, and handles authentication has absorbed too many jobs; keep it as a coordinator. MVC variants differ in who observes whom and whether the view reads the model directly, so follow the framework lifecycle instead of assuming one universal flow.
