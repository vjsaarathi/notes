---
tags:
  - design-pattern
  - java
  - data-access
  - data-access-object
---
# Data Access Object (DAO)

## The idea

A DAO hides the details of reading and writing data behind operations that make sense to the application. Business code calls methods such as findByIsbn or save; the DAO handles SQL, files, or another storage mechanism.

## Java example

~~~~java
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

record Book(String isbn, String title) {}

interface BookDao {
  Optional<Book> findByIsbn(String isbn);
  void save(Book book);
}

final class InMemoryBookDao implements BookDao {
  private final Map<String, Book> rows = new HashMap<>();

  public Optional<Book> findByIsbn(String isbn) {
    return Optional.ofNullable(rows.get(isbn));
  }

  public void save(Book book) {
    rows.put(book.isbn(), book);
  }
}

final class LibraryService {
  private final BookDao books;
  LibraryService(BookDao books) { this.books = books; }

  Book requireBook(String isbn) {
    return books.findByIsbn(isbn)
        .orElseThrow(() -> new IllegalArgumentException("Book not found"));
  }
}
~~~~

LibraryService depends on the DAO interface. The in-memory implementation is convenient in a test; a JDBC implementation can replace it without changing the service.

## When it helps

Use a DAO to isolate a specific persistence mechanism, especially when business logic should be tested without a database.

## Benefits and trade-offs

- SQL and storage decisions stay out of business logic.
- A fake DAO makes focused tests easier.
- An overly generic CRUD DAO may not express the application's actual needs.
- Define transaction ownership and error translation clearly.
- Avoid returning database-specific objects into the domain layer.

A DAO describes data access operations. A Repository often presents domain objects as a collection and may coordinate multiple persistence details. In practice, the terms overlap.

**Repository source:** [data-access-object](https://github.com/iluwatar/java-design-patterns/tree/master/data-access-object).
