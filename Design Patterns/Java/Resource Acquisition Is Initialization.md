---
tags:
  - design-pattern
  - java
  - resource-acquisition-is-initialization
---
# Resource Acquisition Is Initialization (RAII)

Ties resource cleanup to a well-defined scope. In Java, try-with-resources and AutoCloseable provide deterministic release when control exits a block, including on exceptions.

~~~~java
import java.io.*;
class CopyFile {
  static void copy(java.nio.file.Path input,java.nio.file.Path output) throws IOException {
    try (var in=java.nio.file.Files.newInputStream(input);
         var out=java.nio.file.Files.newOutputStream(output)) {
      in.transferTo(out);
    }
  }
}
~~~~

Use for files, sockets, database connections, and locks with a close protocol. Benefits: fewer leaks and reliable cleanup. Pitfalls: not every resource should be closed by every borrower; make ownership clear. Java garbage collection does not replace explicit close.

**Repository example:** [resource-acquisition-is-initialization](https://github.com/iluwatar/java-design-patterns/tree/master/resource-acquisition-is-initialization).

**Common uses:** Use it whenever code owns a file, socket, database handle, lock, or other resource that must be released.


## Tie resource cleanup to a scope

RAII ties a resource's lifetime to an owning object. Java's `AutoCloseable` and try-with-resources reliably close files, sockets, and database statements even if an exception occurs:

~~~~java
try (var reader = Files.newBufferedReader(path)) {
  return reader.readLine();
} // close() runs automatically
~~~~

Declare owned resources in the try header and keep use inside the block. Multiple resources close in reverse order. This is safer than handwritten cleanup and handles suppressed exceptions. A `close` method should release resources the object owns. Do not close objects you did not create unless the API contract says you should. RAII prevents resource leaks; it does not make a resource thread-safe or guarantee remote work succeeded.
