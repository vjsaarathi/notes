---
tags:
  - design-pattern
  - java
  - structural
  - virtual-proxy
---
# Virtual Proxy

A proxy that delays creating a costly object until a method actually needs it.

~~~~java
interface Preview { String render(); }
final class LargePreview implements Preview {
  LargePreview(){System.out.println("loading image data");}
  public String render(){return "image";}
}
final class PreviewProxy implements Preview {
  private LargePreview real;
  public String render() {
    if(real==null) real=new LargePreview();
    return real.render();
  }
}
~~~~

Useful for large images, expensive documents, or remote data. Benefits: faster startup and avoids unused work. Pitfalls: first access has latency and may fail; thread-safe initialization may be required; do not hide repeated expensive loads.

**Repository example:** [virtual-proxy](https://github.com/iluwatar/java-design-patterns/tree/master/virtual-proxy).

## Avoid loading unused objects

A Virtual Proxy represents an expensive object and creates or loads the real object on first use. Both implement the same interface:

~~~~java
interface Image { void draw(); }
final class LazyImage implements Image {
  private final String path; private Image real;
  LazyImage(String path) { this.path = path; }
  public void draw() {
    if (real == null) real = new LoadedImage(path);
    real.draw();
  }
}
~~~~

This helps with large images or remote objects when many are never accessed. It can save startup work, but a slow first method call may surprise the caller. Decide whether loading is thread-safe, whether a failed load is retried, and whether it may happen asynchronously. Eager loading is simpler if use is certain. A virtual proxy controls when work happens; a protection proxy controls permission.
