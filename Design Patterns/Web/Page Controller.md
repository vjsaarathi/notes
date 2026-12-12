---
tags:
  - design-pattern
  - java
  - web
  - page-controller
---
# Page Controller

Gives a specific page or action its own controller. Each controller handles input, coordinates work, and chooses the response for that route.

~~~~java
record Product(String name,int cents) {}
interface Products { Product find(String id); }
final class ProductPageController {
  private final Products products;
  ProductPageController(Products p){products=p;}
  String show(String id) {
    Product p=products.find(id);
    if(p==null) return "404";
    return "<h1>"+p.name()+"</h1><p>"+p.cents()+" cents</p>";
  }
}
~~~~

Useful for small applications where each page has distinct behavior. Benefits: related request logic is localized. Pitfalls: duplicated authentication or formatting across many controllers; share cross-cutting policies and consider a front controller when routing concerns multiply.

**Repository example:** [page-controller](https://github.com/iluwatar/java-design-patterns/tree/master/page-controller).

## One controller for a page or action

A Page Controller handles requests for one page or a closely related group of actions. It parses input, invokes application services, selects a response, and prepares view data. A checkout controller could validate a cart ID, ask `CheckoutService` to place the order, and redirect to confirmation.

Keep transaction rules and reusable business operations in services, not the controller. The controller translates HTTP concepts to application calls and maps outcomes to status codes, redirects, or views. This works well for small sites with independent pages. When pages share authentication or request setup, pair it with a front controller and filters. A controller per page can duplicate behavior if cross-cutting logic is not factored out.
