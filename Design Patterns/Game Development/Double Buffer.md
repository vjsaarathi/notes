---
tags:
  - design-pattern
  - java
  - game-development
  - double-buffer
---
# Double Buffer

Maintains a front buffer currently being displayed and a back buffer being updated. Swapping them avoids exposing partially updated state.

~~~~java
final class FrameBuffers {
  private int[] front=new int[100];
  private int[] back=new int[100];

  int[] drawBuffer(){return back;}
  synchronized void present() {
    int[] old=front;
    front=back;
    back=old;
  }
  synchronized int pixel(int index){return front[index];}
}
~~~~

Useful in rendering and simulations. Benefits: readers see a complete prior frame while the next is prepared. Pitfalls: buffers must not be modified after presentation until swapped back; synchronization and ownership matter. Copying or memory cost may be high.

**Repository example:** [double-buffer](https://github.com/iluwatar/java-design-patterns/tree/master/double-buffer).

## Draw into a hidden frame, then swap

Double Buffer keeps two buffers: one is displayed while the next frame is drawn into the other. When drawing is complete, the buffers swap roles. This avoids showing a partially drawn frame and reduces flicker. The idea can also apply to preparing configuration snapshots before making them visible.

The writer must not modify a buffer while the reader displays it, and the swap must be atomic from the consumer's view. Use it for rendering or read-mostly data that can be prepared separately. It costs extra memory and does not prevent late frames. Graphics libraries provide established swap APIs; use those instead of implementing display synchronization yourself.
