---
tags:
  - design-pattern
  - java
  - web
  - model-view-presenter
---
# Model-View-Presenter (MVP)

Moves presentation decisions into a Presenter that coordinates a passive View and a Model. The View exposes simple methods; the Presenter can be tested without a real UI.

~~~~java
interface LoginView {
  String username();
  void showMessage(String text);
}
interface AuthService { boolean login(String user); }
final class LoginPresenter {
  private final LoginView view; private final AuthService auth;
  LoginPresenter(LoginView v,AuthService a){view=v;auth=a;}
  void submit() {
    boolean ok=auth.login(view.username());
    view.showMessage(ok ? "Welcome" : "Try again");
  }
}
~~~~

Useful for UI-heavy applications where testable presentation logic matters. Benefits: business-facing display decisions are separated from widgets. Pitfalls: verbose view interfaces and presenters that duplicate domain logic. Keep the model as the source of business truth.

**Repository example:** [model-view-presenter](https://github.com/iluwatar/java-design-patterns/tree/master/model-view-presenter).

## Presenter coordinates view and model

In Model-View-Presenter, the view exposes user actions and display methods; a presenter handles those actions, talks to application logic, and tells the view what to show. The view can be kept very passive, making presenter behavior testable without a browser:

~~~~java
interface LoginView { String username(); void showError(String message); void showHome(); }
final class LoginPresenter {
  private final LoginView view; private final AuthService auth;
  void submit() {
    if (auth.valid(view.username())) view.showHome();
    else view.showError("Check your details");
  }
}
~~~~

Use MVP when you want UI decisions in a testable coordinator. Keep business rules in services, not only in the presenter, since other entry points may need them. A presenter can grow too large; split by screen or use case. Compared with MVC, the presenter often actively updates a passive view, though framework variants differ.
