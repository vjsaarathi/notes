---
tags:
  - design-pattern
  - java
  - ui
  - bloc
---
# BLoC (Business Logic Component)

Separates UI events from state transitions. The UI sends events to a component, which emits state updates for the UI to render.

~~~~java
record CounterState(int value) {}
enum CounterEvent { INCREMENT, RESET }
final class CounterBloc {
  private CounterState state=new CounterState(0);
  CounterState on(CounterEvent event) {
    state=switch(event) {
      case INCREMENT -> new CounterState(state.value()+1);
      case RESET -> new CounterState(0);
    };
    return state;
  }
}
~~~~

Useful for predictable stateful interfaces. Benefits: UI logic can be tested without widgets. Pitfalls: event/state plumbing adds ceremony for simple screens; asynchronous event ordering and error states need definition.

**Repository example:** [bloc](https://github.com/iluwatar/java-design-patterns/tree/master/bloc).

## Events produce states that the view renders

BLoC (Business Logic Component) separates UI widgets from business logic. The UI sends events; the component processes them and emits states for rendering. A search may move from idle to loading, then to results or failure:

~~~~java
sealed interface SearchState permits Idle, Loading, Results, Failed {}
record Idle() implements SearchState {}
record Loading() implements SearchState {}
record Results(List<String> items) implements SearchState {}
record Failed(String message) implements SearchState {}
~~~~

Use it for asynchronous screens with several meaningful states. Define ordering, cancellation, and stale-result behavior so an old response cannot replace a newer search. Keep rendering a function of state and avoid invisible mutation. The name is common in Flutter; a Java UI can apply the same idea with queues or streams. It adds ceremony to simple screens, so use local state when that is clearer.
