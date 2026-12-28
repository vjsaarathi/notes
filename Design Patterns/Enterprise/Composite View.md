---
tags:
  - design-pattern
  - java
  - enterprise
  - composite-view
---
# Composite View

Builds a page or screen from reusable subviews arranged as a tree. A shared layout can include header, menu, content, and footer components.

~~~~java
interface View { String render(); }
record TextView(String text) implements View {
  public String render(){return text;}
}
record PageView(java.util.List<View> children) implements View {
  public String render(){return children.stream().map(View::render)
      .collect(java.util.stream.Collectors.joining("\n"));}
}
View page=new PageView(java.util.List.of(
    new TextView("Header"),new TextView("Content"),new TextView("Footer")));
~~~~

Useful for shared page layouts and dashboards. Benefits: reuse and consistent composition. Pitfalls: deeply nested view trees can be hard to trace; keep data loading outside rendering components.

**Repository example:** [composite-view](https://github.com/iluwatar/java-design-patterns/tree/master/composite-view).

## Assemble a screen from smaller views

Composite View combines reusable parts into a larger page, such as a dashboard with navigation, profile summary, and recent activity. Each region can render or update separately while the parent defines composition.

This helps when regions are reused across routes or owned by different teams. Keep each part's data needs explicit. If every widget independently makes remote calls, latency and failure accumulate; a page aggregator or parallel requests with deadlines may be better. Decide whether one failed region gets a fallback or fails the whole page. Avoid deeply nested components that make data flow unclear. Component frameworks commonly implement this pattern; follow their lifecycle and security rules.
