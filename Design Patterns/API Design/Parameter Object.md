---
tags:
  - design-pattern
  - java
  - api-design
  - parameter-object
---
# Parameter Object

## The idea

Parameter Object groups values that naturally belong together into one named type. It can replace a long parameter list and give the values a useful name as a group.

## Java example

~~~~java
import java.time.LocalDate;

record SearchCriteria(
    String phrase,
    LocalDate fromDate,
    LocalDate toDate,
    int pageSize
) {
  SearchCriteria {
    if (pageSize < 1 || pageSize > 100) {
      throw new IllegalArgumentException("pageSize must be 1..100");
    }
    if (fromDate != null && toDate != null && fromDate.isAfter(toDate)) {
      throw new IllegalArgumentException("fromDate must not follow toDate");
    }
  }
}

final class SearchService {
  void search(SearchCriteria criteria) {
    System.out.println("Search for " + criteria.phrase());
  }
}
~~~~

The related inputs travel together and their rules are validated when the criteria object is created. The service method now has a clear parameter rather than several values whose order is easy to mix up.

## When it helps

Use it when a method accepts several related values, when options are passed through several layers, or when validation belongs to the group.

## Benefits and trade-offs

- Gives meaning to a cluster of parameters.
- Makes method signatures easier to evolve.
- Avoids confusing argument order.
- Do not collect unrelated values into a generic bag.
- A parameter object is not automatically a Builder; use a builder if there are many optional settings.
- Avoid creating a new type just to wrap two obvious values used once.

**Repository source:** [parameter-object](https://github.com/iluwatar/java-design-patterns/tree/master/parameter-object).
