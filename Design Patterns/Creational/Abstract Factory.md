---
tags:
  - design-pattern
  - java
  - creational
  - abstract-factory
---
# Abstract Factory

## The idea

Abstract Factory creates a **family of related objects** without making client code name their concrete classes. A light theme needs a light button and light menu; a dark theme needs matching dark versions. The screen should not accidentally mix them.

The roles are product interfaces (what clients use), concrete products (the variations), and concrete factories (which create a matching family).

## Java example

~~~~java
interface Button { void draw(); }
interface Menu { void open(); }
interface WidgetFactory {
  Button createButton();
  Menu createMenu();
}
final class LightButton implements Button {
  public void draw() { System.out.println("light button"); }
}
final class LightMenu implements Menu {
  public void open() { System.out.println("light menu"); }
}
final class DarkButton implements Button {
  public void draw() { System.out.println("dark button"); }
}
final class DarkMenu implements Menu {
  public void open() { System.out.println("dark menu"); }
}
final class LightFactory implements WidgetFactory {
  public Button createButton() { return new LightButton(); }
  public Menu createMenu() { return new LightMenu(); }
}
final class DarkFactory implements WidgetFactory {
  public Button createButton() { return new DarkButton(); }
  public Menu createMenu() { return new DarkMenu(); }
}
final class SettingsScreen {
  private final Button button;
  private final Menu menu;
  SettingsScreen(WidgetFactory factory) {
    button = factory.createButton();
    menu = factory.createMenu();
  }
  void draw() { button.draw(); menu.open(); }
}
class Demo {
  public static void main(String[] args) {
    WidgetFactory theme = new DarkFactory();
    new SettingsScreen(theme).draw();
  }
}
~~~~

SettingsScreen only knows the interfaces. Change the chosen factory to LightFactory and the screen code stays the same. The factory keeps the family consistent.

## When it helps

Use this when related objects must be created together and the application must switch between complete families. Examples include UI themes, cloud-provider clients, or database-specific components.

## Benefits and trade-offs

- Clients stay independent of concrete product classes.
- Related products are guaranteed to belong to one family.
- Adding a new product kind means updating every concrete factory.
- The interfaces add structure; for one simple object, a constructor or injected function is clearer.

Factory Method chooses one product through a creator method. Abstract Factory creates several related products. Builder assembles one configured object.

**Repository source:** [abstract-factory](https://github.com/iluwatar/java-design-patterns/tree/master/abstract-factory).
