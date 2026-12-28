---
tags:
  - design-pattern
  - java
  - web
  - view-helper
---
# View Helper

Moves formatting and small presentation tasks out of templates or views into reusable helpers.

~~~~java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
final class ViewHelpers {
  private static final DateTimeFormatter SHORT =
      DateTimeFormatter.ofPattern("d MMM uuuu");
  static String date(LocalDate day){return SHORT.format(day);}
  static String escapeHtml(String text) {
    return text.replace("&","&amp;").replace("<","&lt;").replace(">","&gt;");
  }
}
~~~~

Use helpers for formatting and small presentation transformations. Benefits: templates are easier to read and formatting is consistent. Pitfalls: helpers should not fetch data or hide business decisions; escaping rules depend on output context, so use a tested framework escaper for production.

**Repository example:** [view-helper](https://github.com/iluwatar/java-design-patterns/tree/master/view-helper).

**Common uses:** Use it to keep formatting and small presentation transformations out of templates.


## Put repeated display work in helpers

A View Helper is a small function or object used by templates to format or render repeated presentation. It might format a date for the user's locale, show a currency amount, or build a safe link:

~~~~java
final class MoneyView {
  String format(long cents) {
    return "$" + String.format("%.2f", cents / 100.0);
  }
}
~~~~

Use helpers to avoid duplicating formatting across templates. Keep them focused and deterministic so they can be tested without a browser. They should not perform hidden database lookups or own business decisions. Pass required data into the view model, then format it. Let the template engine escape output for the destination context rather than using ad-hoc string replacement.
