---
tags:
  - design-pattern
  - java
  - functional
  - trampoline
---
# Trampoline

Turns recursive computation into a sequence of deferred steps evaluated in a loop, avoiding stack overflow from deep recursion.

~~~~java
import java.util.function.Supplier;
sealed interface Bounce<T> permits Done,More {
  @SuppressWarnings("unchecked")
  static <T> T run(Bounce<T> step) {
    while(step instanceof More<?> more) step=(Bounce<T>)more.next().get();
    return ((Done<T>)step).value();
  }
}
record Done<T>(T value) implements Bounce<T> {}
record More<T>(Supplier<Bounce<T>> next) implements Bounce<T> {}

static Bounce<Long> sum(long n,long acc) {
  return n==0 ? new Done<>(acc) : new More<>(() -> sum(n-1,acc+n));
}
long total=Bounce.run(sum(100_000,0));
~~~~

The exact pattern uses deferred steps to make recursion iterative. Useful for deeply recursive interpreters or computations. Pitfalls: more types and indirection; Java does not optimize tail calls automatically; use a loop when it is simpler.

**Repository example:** [trampoline](https://github.com/iluwatar/java-design-patterns/tree/master/trampoline).
**Benefit:** Benefit: deeply recursive logic can run without consuming one call-stack frame per step.


## Turn deep recursion into repeated steps

A trampoline represents recursive work as deferred steps. A loop evaluates the next step, rather than placing each recursive call on Java's call stack. This avoids stack overflow for deep recursive processes:

~~~~java
sealed interface Step permits Done, More {}
record Done(int value) implements Step {}
record More(Supplier<Step> next) implements Step {}
static int run(Step step) {
  while (step instanceof More more) step = more.next().get();
  return ((Done) step).value();
}
~~~~

A recursive algorithm must return `More(() -> nextStep)` instead of immediately calling itself. Use this when recursion is natural and can become very deep. It adds allocations and indirection, so an ordinary loop is better when straightforward. Keep deferred steps pure or control side effects because evaluation happens later.
