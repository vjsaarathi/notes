---
tags:
  - design-pattern
  - java
  - structural
  - proxy
---
# Proxy

## The idea

A Proxy is a stand-in for another object. It implements the same interface, but controls when or whether a call reaches the real object. Common proxies delay expensive creation, check permissions, cache results, or communicate with a remote service.

The key idea is that the caller uses the same contract in both cases. The caller should still understand if a call may be slow or fail, especially when the proxy represents a remote service.

## Java example: lazy image loading

~~~~java
interface Image {
  void show();
}

final class RealImage implements Image {
  private final String fileName;

  RealImage(String fileName) {
    this.fileName = fileName;
    loadFromDisk();
  }

  private void loadFromDisk() {
    System.out.println("Loading large image " + fileName);
  }

  public void show() {
    System.out.println("Showing " + fileName);
  }
}

final class ImageProxy implements Image {
  private final String fileName;
  private RealImage realImage;

  ImageProxy(String fileName) {
    this.fileName = fileName;
  }

  public void show() {
    if (realImage == null) {
      realImage = new RealImage(fileName);
    }
    realImage.show();
  }
}

class Demo {
  public static void main(String[] args) {
    Image cover = new ImageProxy("cover.jpg");
    System.out.println("Page layout created; image is not loaded yet");
    cover.show(); // First call loads it.
    cover.show(); // Reuses the same RealImage.
  }
}
~~~~

The proxy lets a page hold an Image without immediately loading its bytes. On first use it creates the real object; later calls delegate to that object.

## When it helps

Use a proxy for lazy loading, access checks, remote-service clients, caching, rate limiting, or metrics around a stable interface.

## Benefits and trade-offs

- Can control expensive or sensitive access without changing callers.
- Keeps access policy in one boundary.
- Adds another layer, which can hide latency or failure if the contract is unclear.
- A proxy may need synchronization if multiple threads can trigger lazy initialization.
- Do not make remote operations appear infallible or as cheap as local method calls.

## Related patterns

Decorator also wraps the same interface, but its goal is to add behavior. Proxy controls access to the real object. Adapter changes an interface. Facade simplifies a group of subsystem APIs.

**Repository source:** [proxy](https://github.com/iluwatar/java-design-patterns/tree/master/proxy).
