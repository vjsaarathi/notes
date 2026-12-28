---
tags:
  - design-pattern
  - java
  - creational
  - factory-method
---
# Factory Method

## The idea

Factory Method gives subclasses a method for choosing which product to create. The base creator defines a workflow using a product interface, while a concrete creator supplies the product. The caller can use the workflow without constructing the concrete product itself.

## Java example

~~~~java
interface ReportExporter {
  void export(String report);
}
final class CsvExporter implements ReportExporter {
  public void export(String report) { System.out.println("CSV: " + report); }
}
final class JsonExporter implements ReportExporter {
  public void export(String report) { System.out.println("JSON: " + report); }
}

abstract class ReportJob {
  protected abstract ReportExporter createExporter();

  public final void run(String report) {
    validate(report);
    createExporter().export(report);
  }

  private void validate(String report) {
    if (report == null || report.isBlank()) throw new IllegalArgumentException();
  }
}
final class CsvReportJob extends ReportJob {
  protected ReportExporter createExporter() { return new CsvExporter(); }
}
final class JsonReportJob extends ReportJob {
  protected ReportExporter createExporter() { return new JsonExporter(); }
}

class Demo {
  public static void main(String[] args) {
    ReportJob job = new CsvReportJob();
    job.run("Quarterly totals");
  }
}
~~~~

The base job owns the common algorithm. Its factory method selects the exporter. A new exporter can be paired with a new creator without changing the existing workflow.

## When it helps

Use it in frameworks, plugin systems, or workflows where subclasses should choose product implementations.

## Benefits and trade-offs

- Creation is separated from the workflow that uses the product.
- Concrete products can be added behind a stable interface.
- Each product choice may require another creator subclass.
- If selection is just data-driven configuration, a map of suppliers or an injected factory may be simpler.

Factory Method uses inheritance to choose a product. Abstract Factory creates a family of products; Builder constructs one configurable product.

**Repository source:** [factory-method](https://github.com/iluwatar/java-design-patterns/tree/master/factory-method).
