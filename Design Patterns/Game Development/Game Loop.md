---
tags:
  - design-pattern
  - java
  - game-development
  - game-loop
---
# Game Loop

Repeats input processing, state updates, and rendering while a game is active. A fixed or capped timestep helps behavior remain consistent across hardware.

~~~~java
final class Loop {
  void run() {
    long previous=System.nanoTime();
    while(!Thread.currentThread().isInterrupted()) {
      long now=System.nanoTime();
      double dt=Math.min((now-previous)/1_000_000_000.0,0.05);
      previous=now;
      processInput();
      update(dt);
      render();
    }
  }
  void processInput() {}
  void update(double dt) {}
  void render() {}
}
~~~~

Useful in interactive simulations. Benefits: predictable central cycle. Pitfalls: busy loops waste CPU; rendering and update cadence can differ; cap large delta after pauses. Real applications should wait for timing or use a framework loop.

**Repository example:** [game-loop](https://github.com/iluwatar/java-design-patterns/tree/master/game-loop).

## Repeat input, update, and render

A game loop repeatedly gathers input, updates state, and draws a frame. A fixed simulation step helps physics remain consistent when frame rates vary. A production loop commonly accumulates elapsed time and runs zero or more fixed updates before rendering:

~~~~java
accumulator += elapsedSeconds;
while (accumulator >= STEP) {
  update(STEP);
  accumulator -= STEP;
}
render();
~~~~

This avoids giant physics jumps after a pause. Cap accumulated time so catch-up work does not spiral. Use a loop for games and simulations that continuously update a world. Separate input, simulation, and rendering, and respect the graphics toolkit's required thread. A fixed update makes simulation steadier but may need interpolation for smooth rendering.
