---
tags:
  - design-pattern
  - java
  - api-design
  - partial-response
---
# Partial Response

Returns useful pieces of a response as they become available rather than waiting for every piece to finish.

~~~~java
import java.util.concurrent.Flow;
import java.util.concurrent.SubmissionPublisher;

final class ReportStream extends SubmissionPublisher<String> {
  void start() {
    new Thread(() -> {
      submit("Summary ready"); // Client can render this immediately.
      submit("Detailed results ready");
      close();
    }).start();
  }
}

class Demo {
  public static void main(String[] args) {
    var report = new ReportStream();
    report.subscribe(new Flow.Subscriber<>() {
      private Flow.Subscription subscription;
      public void onSubscribe(Flow.Subscription s) { subscription=s; s.request(1); }
      public void onNext(String chunk) { System.out.println(chunk); subscription.request(1); }
      public void onError(Throwable error) { error.printStackTrace(); }
      public void onComplete() { System.out.println("complete"); }
    });
    report.start();
  }
}
~~~~

A server can stream records using Flow, Server-Sent Events, or HTTP chunking. Useful for large reports, dashboards, and long-running searches. Benefits: quicker perceived response and lower buffering. Pitfalls: clients must handle incomplete streams, cancellation, and errors after headers are sent; use backpressure and define ordering.

**Repository example:** [partial-response](https://github.com/iluwatar/java-design-patterns/tree/master/partial-response).
