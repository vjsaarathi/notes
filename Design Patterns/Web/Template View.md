---
tags:
  - design-pattern
  - java
  - web
  - template-view
---
# Template View

Keeps a page's shared structure in a template while inserting dynamic values for each response.

~~~~java
record PageData(String title,String body) {}
final class HtmlPage {
  String render(PageData data) {
    return "<html><title>"+escape(data.title())+"</title><body>"
        +escape(data.body())+"</body></html>";
  }
  private String escape(String s) {
    return s.replace("&","&amp;").replace("<","&lt;").replace(">","&gt;");
  }
}
~~~~

Useful for server-rendered pages and repeated layouts. Benefits: consistent structure and separate content. Pitfalls: context-sensitive escaping is easy to get wrong; use a trusted template engine and never concatenate untrusted input directly.

**Repository example:** [templateview](https://github.com/iluwatar/java-design-patterns/tree/master/templateview).

## Render a model through a template

A Template View is a presentation file with placeholders and small display decisions. Application code supplies data, and a template engine creates HTML. Pass a title and product list to a template instead of concatenating strings in a controller. The template should decide how to display values, not whether an order is valid.

Templates let designers and developers work separately and centralize escaping. Always use context-aware escaping for untrusted values; disabling it can create cross-site scripting vulnerabilities. Keep calculations and database access out of templates. Prepare display values in a presentation model. Templates suit server-rendered pages and emails; component-based clients may use another approach.
