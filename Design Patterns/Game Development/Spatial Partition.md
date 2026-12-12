---
tags:
  - design-pattern
  - java
  - game-development
  - spatial-partition
---
# Spatial Partition

Organizes objects by location so nearby-object queries inspect a small region rather than every object.

~~~~java
import java.util.*;
record Point(double x,double y) {}
final class GridIndex {
  private final Map<String,List<Point>> cells=new HashMap<>();
  void add(Point p) {
    String key=((int)p.x()/10)+":"+((int)p.y()/10);
    cells.computeIfAbsent(key,k->new ArrayList<>()).add(p);
  }
  List<Point> inCell(int x,int y) {
    return List.copyOf(cells.getOrDefault((x/10)+":"+(y/10),List.of()));
  }
}
~~~~

Useful for collision checks, maps, and location search with many entities. Benefits: faster local queries. Pitfalls: moving objects must be reindexed; cell size trades memory for query work; large queries still visit many cells. Benchmark against a simple list first.

**Repository example:** [spatial-partition](https://github.com/iluwatar/java-design-patterns/tree/master/spatial-partition).

## Search nearby candidates efficiently

Spatial Partition groups objects by location so a query checks nearby candidates rather than every object. A uniform grid maps coordinates to cells and stores objects in those cells. A proximity query checks its cell and neighbors, then performs exact distance checks on candidates.

Use it for collision candidates, proximity alerts, or selecting nearby entities in a large world. Cell size needs tuning: large cells return many irrelevant candidates, while tiny cells add bookkeeping. Moving objects must be removed from old cells and inserted into new ones. A grid works well for similarly sized objects and fairly even distributions; for uneven spatial density or varied scales, consider a quadtree, R-tree, or spatial hash.
