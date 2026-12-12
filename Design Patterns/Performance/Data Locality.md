---
tags:
  - design-pattern
  - java
  - performance
  - data-locality
---
# Data Locality

Arranges data so computations access nearby memory together, improving CPU cache behavior and reducing pointer chasing.

~~~~java
// Contiguous primitive arrays are often more cache-friendly than many tiny objects.
final class Positions {
  final float[] x;
  final float[] y;
  Positions(int size){x=new float[size];y=new float[size];}
  float distanceSquared(int i) { return x[i]*x[i]+y[i]*y[i]; }
}
~~~~

Useful in simulations, graphics, and high-throughput processing after profiling identifies memory access as a bottleneck. Benefits: better cache utilization. Pitfalls: less object-oriented representation and more complex indexing; optimize only measured hot paths.

**Repository example:** [data-locality](https://github.com/iluwatar/java-design-patterns/tree/master/data-locality).

## Keep data used together physically close

Data Locality arranges memory so related values are stored near each other, improving CPU cache use and reducing pointer chasing. A simulation may process positions in a flat array rather than traversing scattered object references. Structure data around the operations that consume it.

This helps in measured hot loops, numerical computing, rendering, and large simulations. The trade-off is less object-oriented convenience and harder mapping between IDs and records. Profile first; database waits, allocation, or algorithmic complexity may matter more. In Java, arrays and primitive collections can improve locality, but premature optimization harms maintainability. Keep a clear object-facing API and isolate optimized storage behind it.
