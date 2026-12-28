---
tags:
  - design-pattern
  - java
  - api-design
  - execute-around
---
# Execute Around

## The idea

Execute Around moves repeated setup and cleanup into a helper, then lets the caller provide the work that happens in the middle. The helper “surrounds” the callback with a resource lifecycle.

Java's try-with-resources is a built-in example: open a resource, run some work, and close it even if the work fails.

## Java example: safely reading a file

~~~~java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

final class FileReaderHelper {
  static String firstLine(Path path) throws IOException {
    try (BufferedReader reader = Files.newBufferedReader(path)) {
      return reader.readLine();
    } // close() runs on normal return or exception
  }
}
~~~~

The caller does not need a finally block. For a reusable helper that lets callers choose the work, pass a function:

~~~~java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.function.Function;

final class WithFile {
  static <T> T read(Path path, Function<BufferedReader, T> work)
      throws IOException {
    try (BufferedReader reader = Files.newBufferedReader(path)) {
      return work.apply(reader);
    }
  }
}

// Example call:
// String first = WithFile.read(path, reader -> reader.readLine());
~~~~

## When it helps

Use Execute Around for files, locks, database transactions, temporary settings, and other operations that must pair setup with cleanup.

## Benefits and trade-offs

- Cleanup rules live in one place and are less likely to be forgotten.
- Callers provide only the useful work.
- The callback can still throw or block; define how failures are propagated.
- Generic callback helpers can hide control flow if overused.
- For ordinary AutoCloseable resources, prefer Java's standard try-with-resources rather than building a custom abstraction.

**Repository source:** [execute-around](https://github.com/iluwatar/java-design-patterns/tree/master/execute-around).
