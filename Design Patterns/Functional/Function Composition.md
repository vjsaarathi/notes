---
tags:
  - design-pattern
  - java
  - functional
  - function-composition
---
# Function Composition

Combines small functions into a new function. Java's Function.andThen runs left-to-right; compose runs the supplied function first.

~~~~java
import java.util.function.Function;
Function<String,String> trim=String::trim;
Function<String,String> upper=String::toUpperCase;
Function<String,Integer> length=String::length;
Function<String,Integer> normalizedLength=trim.andThen(upper).andThen(length);
int n=normalizedLength.apply(" hello ");
~~~~

Useful for data transformations, parsing, and pipelines. Benefits: reusable focused steps. Pitfalls: side effects make order important and long chains can be hard to debug; name complex composed functions and handle exceptions explicitly.

**Repository example:** [function-composition](https://github.com/iluwatar/java-design-patterns/tree/master/function-composition).

## Connect small functions in order

Composition connects the output of one function to another's input. `andThen` means “run this, then that”; `compose` means “run the supplied function first”:

~~~~java
Function<String, String> trim = String::trim;
Function<String, Integer> length = String::length;
Function<String, Integer> trimmedLength = trim.andThen(length);
System.out.println(trimmedLength.apply(" hello ")); // 5
~~~~

Composition helps reuse transformations and makes their order explicit. Name meaningful intermediate functions so long chains stay readable. Pure functions compose predictably; side effects, exceptions, and I/O need explicit handling and may be clearer in a pipeline or result type.
