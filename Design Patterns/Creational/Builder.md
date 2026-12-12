---
tags:
  - design-pattern
  - java
  - creational
  - builder
---
# Builder

## The idea

Builder creates an object through named configuration steps. It helps when a constructor would have many parameters, especially optional ones. A call like new ServerConfig("api.example.test", 443, true, 20) hides what each value means; a builder names each option and validates the finished object.

## Java example: immutable request configuration

~~~~java
final class HttpRequest {
  private final String url;
  private final String method;
  private final int timeoutSeconds;
  private final boolean followRedirects;

  private HttpRequest(Builder b) {
    if (b.url == null || b.url.isBlank()) throw new IllegalArgumentException("URL required");
    if (b.timeoutSeconds <= 0) throw new IllegalArgumentException("Timeout must be positive");
    url = b.url;
    method = b.method;
    timeoutSeconds = b.timeoutSeconds;
    followRedirects = b.followRedirects;
  }

  String url() { return url; }
  String method() { return method; }
  int timeoutSeconds() { return timeoutSeconds; }
  boolean followsRedirects() { return followRedirects; }

  static final class Builder {
    private final String url;
    private String method = "GET";
    private int timeoutSeconds = 10;
    private boolean followRedirects = true;

    Builder(String url) { this.url = url; }
    Builder method(String value) { method = value; return this; }
    Builder timeoutSeconds(int value) { timeoutSeconds = value; return this; }
    Builder followRedirects(boolean value) { followRedirects = value; return this; }
    HttpRequest build() { return new HttpRequest(this); }
  }
}

class Demo {
  public static void main(String[] args) {
    HttpRequest request = new HttpRequest.Builder("https://api.example.test")
        .method("POST")
        .timeoutSeconds(20)
        .followRedirects(false)
        .build();
    System.out.println(request.method() + " " + request.url());
  }
}
~~~~

Each option is named. build() validates once and creates an immutable result, so callers cannot later put the request into an invalid state.

## When it helps

Use Builder for configuration objects, requests, test fixtures, queries, and domain values with several optional settings or rules involving multiple fields.

## Benefits and trade-offs

- Named settings are easier to read than positional arguments.
- Defaults and validation live in one construction path.
- The final object can be immutable.
- Builder adds code and can duplicate defaults. For a simple value, a record or constructor is clearer.
- Do not reuse a mutable builder concurrently or assume it is safe to share.

Builder assembles one configured object. Factory chooses which concrete object to create.

**Repository source:** [builder](https://github.com/iluwatar/java-design-patterns/tree/master/builder).
