---
tags:
  - design-pattern
  - java
  - data-access
  - single-table-inheritance
---
# Single Table Inheritance

Stores an inheritance hierarchy in one table, with a discriminator column telling which subtype each row represents.

~~~~java
record MediaRow(String kind,String title,Integer pages,Integer duration) {}
sealed interface Media permits Book,Audio {}
record Book(String title,int pages) implements Media {}
record Audio(String title,int minutes) implements Media {}
final class MediaMapper {
  Media map(MediaRow r) {
    return switch(r.kind()) {
      case "BOOK" -> new Book(r.title(),r.pages());
      case "AUDIO" -> new Audio(r.title(),r.duration());
      default -> throw new IllegalArgumentException("unknown kind");
    };
  }
}
~~~~

Useful when subtype count is small and queries should avoid joins. Benefits: simple reads. Pitfalls: many nullable columns and database constraints that depend on the discriminator; schema changes affect all types.

**Repository example:** [single-table-inheritance](https://github.com/iluwatar/java-design-patterns/tree/master/single-table-inheritance).

## Store a class hierarchy in one table

Single Table Inheritance stores parent and subtype fields in one table, with a discriminator such as `kind` identifying the concrete type. A payment table might include both card-specific and bank-transfer-specific columns, leaving irrelevant columns null.

This makes polymorphic reads simple and avoids joins. The trade-off is a wide table with nullable columns and weaker subtype-specific constraints. Add database checks or application validation so a card row has card details and a transfer row has bank details. This fits small, stable hierarchies with similar access patterns. If subtypes have many distinct fields or evolve independently, joined tables or separate tables may be clearer. Keep discriminator mappings explicit and plan how old rows behave when adding a subtype.
