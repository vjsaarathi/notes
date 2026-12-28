---
tags:
  - design-pattern
  - java
  - behavioral
  - template-method
---
# Template Method

## The idea

Template Method defines the fixed outline of an algorithm in a base class, while subclasses fill in selected steps. The overall sequence stays consistent even though details vary.

## Java example: importing different file formats

~~~~java
abstract class Importer {
  // final prevents subclasses from changing the overall workflow.
  public final void importFile(String file) {
    validate(file);
    String records = read(file);
    parse(records);
    save();
  }

  protected void validate(String file) {
    if (file == null || file.isBlank()) {
      throw new IllegalArgumentException("file is required");
    }
  }

  protected abstract String read(String file);
  protected abstract void parse(String contents);

  protected void save() {
    System.out.println("Saving imported records");
  }
}

final class CsvImporter extends Importer {
  protected String read(String file) {
    return "name,age";
  }
  protected void parse(String contents) {
    System.out.println("Parsing CSV: " + contents);
  }
}
~~~~

The base class owns the order: validate, read, parse, save. A subclass changes only format-specific steps. Common setup and error rules remain shared.

## When it helps

Use this pattern when several workflows share a stable sequence but need different implementations for a few steps: file imports, report generation, test fixtures, or data processing.

## Benefits and trade-offs

- The shared algorithm cannot drift between implementations.
- Subclasses customize only designated steps.
- Inheritance couples subclasses to the base class; a base-class change can affect all of them.
- Too many hooks make the algorithm hard to understand.
- If steps vary independently, compose strategies or functions instead of making a subclass for every combination.

**Repository source:** [template-method](https://github.com/iluwatar/java-design-patterns/tree/master/template-method).
