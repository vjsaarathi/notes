---
tags:
  - design-pattern
  - java
  - web
  - model-view-intent
---
# Model-View-Intent (MVI)

Uses a unidirectional loop: user Intent enters, a reducer or update step creates a new Model state, and the View renders that state. This makes UI state transitions explicit.

~~~~java
record State(int count,String message) {}
enum Intent { INCREMENT, RESET }
final class CounterReducer {
  State reduce(State state,Intent intent) {
    return switch(intent) {
      case INCREMENT -> new State(state.count()+1,"Updated");
      case RESET -> new State(0,"Reset");
    };
  }
}
~~~~

Useful for complex screens with many events and asynchronous updates. Benefits: predictable state changes and easier replay/debugging. Pitfalls: immutable state copies and event plumbing add ceremony; keep side effects separate from pure reduction.

**Repository example:** [model-view-intent](https://github.com/iluwatar/java-design-patterns/tree/master/model-view-intent).

## Describe user intent as an event

Model-View-Intent (MVI) represents user actions as intents, processes them into state changes, and renders the resulting state. A user might submit `Search("tea")`; the application transitions to loading, then to results or an error. This makes the flow one-directional and explicit:

~~~~java
record SearchIntent(String query) {}
sealed interface SearchState permits Loading, Results, SearchError {}
~~~~

Use MVI when screens have asynchronous, event-heavy behavior and replayable state transitions are useful. Define how duplicate intents, cancellation, and stale responses work. Keep rendering a function of state, and put side effects such as network requests in a clear effect handler. The pattern can add ceremony to a simple screen; use local state when there are few interactions. Framework-specific MVI conventions vary, so document your intent and state contracts.
