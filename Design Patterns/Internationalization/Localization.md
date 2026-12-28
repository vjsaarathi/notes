---
tags:
  - design-pattern
  - java
  - internationalization
  - localization
---
# Localization

Separates user-visible text and locale-dependent formatting from program logic so the same application can serve different languages and conventions.

~~~~java
import java.util.*;
final class Labels {
  private final ResourceBundle bundle;
  Labels(Locale locale){bundle=ResourceBundle.getBundle("messages",locale);}
  String text(String key){return bundle.getString(key);}
}
var labels=new Labels(Locale.FRENCH);
String welcome=labels.text("welcome");
~~~~

Use ResourceBundle and locale-aware number/date formatting. Benefits: language support without duplicating business logic. Pitfalls: concatenating translated fragments breaks grammar; fallback locales and missing keys need handling; store instants in timezone-aware types and format at the presentation edge.

**Repository example:** [localization](https://github.com/iluwatar/java-design-patterns/tree/master/localization).

**Common uses:** Use it when the same user-facing application must support different languages, locales, date formats, or currencies.


## Adapt language and regional conventions

Localization selects translated text and regional representations for a locale, including dates, numbers, currencies, and plural forms. Java `ResourceBundle` loads translated message catalogs:

~~~~java
Locale locale = Locale.forLanguageTag("fr-FR");
ResourceBundle messages = ResourceBundle.getBundle("Messages", locale);
String greeting = messages.getString("greeting");
~~~~

Use locale-aware formatters rather than fixed punctuation. A language is not the same as a country, plural rules vary, and translators may need to reorder placeholders. Keep user-visible text out of code. Store timestamps with timezone information and convert for display. Test long translations, right-to-left layout, daylight-saving boundaries, and missing messages. Locale is not a security signal.
