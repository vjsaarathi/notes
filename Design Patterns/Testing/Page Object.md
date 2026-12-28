---
tags:
  - design-pattern
  - java
  - testing
  - page-object
---
# Page Object

Wraps a web page's controls and actions in a helper class so UI tests describe user behavior rather than locator details.

~~~~java
interface Browser {
  void click(String selector);
  String text(String selector);
  void type(String selector,String value);
}
final class LoginPage {
  private final Browser browser;
  LoginPage(Browser b){browser=b;}
  void login(String user,String password) {
    browser.type("#username",user);
    browser.type("#password",password);
    browser.click("#submit");
  }
  String error(){return browser.text(".error");}
}
~~~~

Useful for browser automation suites with repeated page interactions. Benefits: locator changes are localized and tests read clearly. Pitfalls: page objects should not contain assertions for every scenario or grow into a generic test framework; prefer semantic actions over exposing every raw selector.

**Repository example:** [page-object](https://github.com/iluwatar/java-design-patterns/tree/master/page-object).

## Wrap page controls in a page object

A Page Object represents a web page's controls and actions so tests describe user behavior instead of raw selectors. A login page can expose `loginAs(user, password)` and return the next page object. If markup changes, selector updates stay in one place.

Use page objects in browser tests that exercise the real UI. Keep assertions about outcomes in tests where possible; page objects should model interactions, not become a general test framework. Avoid long methods that automate a whole workflow and hide which step failed. Prefer stable accessible labels or test IDs over brittle CSS paths. Browser tests are slow and can be flaky, so reserve them for important end-to-end paths and cover detailed business rules with faster unit or service tests.
