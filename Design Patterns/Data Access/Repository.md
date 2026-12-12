---
tags:
  - design-pattern
  - java
  - data-access
  - repository
---
# Repository

## The idea

A Repository offers a collection-like interface for loading and saving domain objects while hiding how they are stored. The application describes what data it needs; a repository handles the persistence mechanism.

## Java example

~~~~java
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

record Product(String id, String name, int cents) {}
interface ProductRepository {
  Optional<Product> findById(String id);
  void save(Product product);
}

final class InMemoryProducts implements ProductRepository {
  private final Map<String, Product> products = new HashMap<>();
  public Optional<Product> findById(String id) {
    return Optional.ofNullable(products.get(id));
  }
  public void save(Product product) {
    products.put(product.id(), product);
  }
}

final class RenameProduct {
  private final ProductRepository products;
  RenameProduct(ProductRepository products) { this.products = products; }
  void execute(String id, String newName) {
    Product old = products.findById(id).orElseThrow();
    products.save(new Product(old.id(), newName, old.cents()));
  }
}
~~~~

The in-memory implementation can be replaced by a database-backed one. In a domain-driven design, repositories usually correspond to aggregate roots rather than every database table.

## When it helps

Use a Repository when application logic should ask domain-oriented questions without depending on SQL or ORM details.

## Benefits and trade-offs

- Separates persistence technology from use-case logic.
- Makes substitutes useful in tests.
- A generic CRUD wrapper may add no domain value and can hide inefficient queries.
- Document transaction and consistency behavior.
- Avoid loading entire object graphs when the use case needs only a projection.

**Repository source:** [repository](https://github.com/iluwatar/java-design-patterns/tree/master/repository).
