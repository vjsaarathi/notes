---
tags:
  - design-pattern
  - java
  - ui
  - flux
---
# Flux

Uses unidirectional data flow: actions are dispatched, stores update state, and views render the resulting state. Views do not directly mutate shared stores.

~~~~java
record CounterState(int count) {}
enum Action { INCREMENT }
final class CounterStore {
  private CounterState state=new CounterState(0);
  CounterState dispatch(Action action) {
    if(action==Action.INCREMENT) state=new CounterState(state.count()+1);
    return state;
  }
}
~~~~

Useful in complex client applications where many components depend on shared state. Benefits: predictable updates and easier debugging. Pitfalls: dispatch/store infrastructure can be excessive for small views; avoid putting side effects unpredictably inside reducers.

**Repository example:** [flux](https://github.com/iluwatar/java-design-patterns/tree/master/flux).

## Keep state changes flowing one way

Flux uses a one-way flow: a view dispatches an action, a dispatcher delivers it, stores update state, and views render the result. The direction makes changes easier to trace. A reducer can calculate a new immutable state:

~~~~java
record CounterState(int count) {}
record Increment() {}
static CounterState reduce(CounterState s, Increment action) {
  return new CounterState(s.count() + 1);
}
~~~~

Use this when many components share state or event order is hard to follow. Explicit actions help with debugging and replay, while immutable state avoids hidden changes. It adds boilerplate for simple screens. Keep network requests and other side effects in a clear effect handler, not a pure reducer. Flux and Redux-like systems are related but differ in dispatcher/store details.
