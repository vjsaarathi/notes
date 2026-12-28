---
tags:
  - design-pattern
  - java
  - study-guide
  - gof-patterns-beginner-workbook
---
# GoF Patterns — Beginner Workbook

These are the classic object-oriented patterns in the repository. The code highlights the central idea; in a real Java project, put public types in separate files. The goal is to recognize trade-offs, not to add patterns everywhere. Start simple and add indirection when a real change request makes it useful.

## Creational patterns

### Abstract Factory
Creates a matching family of objects. Useful for themes or provider-specific clients. It keeps clients independent of concrete classes, but adding a new product kind means updating each factory.

```java
interface Button { void paint(); }
interface Menu { void open(); }
interface UiFactory { Button button(); Menu menu(); }
class LightFactory implements UiFactory {
  public Button button() { return () -> System.out.println("light button"); }
  public Menu menu() { return () -> System.out.println("light menu"); }
}
class Screen {
  private final Button button; private final Menu menu;
  Screen(UiFactory f) { button=f.button(); menu=f.menu(); }
  void draw() { button.paint(); menu.open(); }
}
```

### Builder
Builds a configurable object in readable steps. Useful when many options exist. Validate once at build time; avoid a builder for a simple two-field value.

```java
record Request(String url, String method, int timeoutSeconds) {
  static class Builder {
    private final String url; private String method="GET"; private int timeout=5;
    Builder(String url) { this.url=url; }
    Builder method(String m) { method=m; return this; }
    Builder timeout(int seconds) { timeout=seconds; return this; }
    Request build() {
      if (url==null || url.isBlank() || timeout<=0) throw new IllegalArgumentException();
      return new Request(url,method,timeout);
    }
  }
}
Request r = new Request.Builder("https://example.test").method("POST").timeout(10).build();
```

### Factory Method
A creator subclass chooses which product to make. Useful for exporters and plugin systems. It removes product selection from callers; many tiny creator classes can be overkill.

```java
interface Exporter { void export(String text); }
class CsvExporter implements Exporter { public void export(String s){ System.out.println("CSV "+s); } }
abstract class ExportJob {
  protected abstract Exporter create();
  void run(String data) { create().export(data); }
}
class CsvJob extends ExportJob { protected Exporter create(){ return new CsvExporter(); } }
```

### Prototype
Makes a configured copy of an existing object. Useful for expensive templates. Define whether copies are deep or shallow; shared mutable children are a common bug.

```java
record Point(int x,int y) {}
record Stamp(String text,Point at) {
  Stamp copyAt(int x,int y) { return new Stamp(text,new Point(x,y)); }
}
Stamp draft=new Stamp("DRAFT",new Point(0,0));
Stamp onPage=draft.copyAt(10,20);
```

### Singleton
Restricts a type to one instance. Use sparingly; global access hides dependencies and complicates tests. Prefer dependency injection. If truly needed, an enum handles serialization safely.

```java
enum Metrics {
  INSTANCE;
  private final java.util.concurrent.atomic.LongAdder hits=new java.util.concurrent.atomic.LongAdder();
  void hit(){ hits.increment(); }
  long hits(){ return hits.sum(); }
}
Metrics.INSTANCE.hit();
```

## Structural patterns

### Adapter
Translates one interface into another; see [[Adapter pattern]]. Good for legacy or vendor APIs. Ensure translation preserves errors and meaning.

### Bridge
Separates two dimensions that should vary independently, such as alert type and delivery method. Avoids a subclass for every combination; adds indirection when there is only one dimension.

```java
interface Sender { void send(String user,String text); }
class Email implements Sender { public void send(String u,String t){ System.out.println("email "+u+": "+t); } }
abstract class Alert {
  protected final Sender sender;
  Alert(Sender s){ sender=s; }
  abstract void notify(String user);
}
class SecurityAlert extends Alert {
  SecurityAlert(Sender s){ super(s); }
  void notify(String user){ sender.send(user,"New sign-in"); }
}
```

### Composite
Treats a tree of leaves and groups uniformly; see [[Composite Pattern]]. Useful for folders, menus, and UI trees. Define how invalid operations on leaves behave, and prevent cycles.

### Decorator
Wraps an object with the same interface to add behavior. Useful for streams, logging, and compression. Wrapper order matters, and long wrapper chains can be hard to debug.

```java
interface Message { String text(); }
record Plain(String text) implements Message {}
record Bracket(Message inner) implements Message {
  public String text(){ return "["+inner.text()+"]"; }
}
record Uppercase(Message inner) implements Message {
  public String text(){ return inner.text().toUpperCase(); }
}
Message m=new Bracket(new Uppercase(new Plain("hello"))); // [HELLO]
```

### Facade
Presents a small task-focused API over a complex subsystem; see [[Facade pattern]]. Useful at module boundaries. Keep it cohesive so it does not become a giant “do everything” class.

### Flyweight
Shares reusable intrinsic state and keeps per-use state outside. Useful for many glyphs or game objects. Shared state must be immutable; measure memory before adding a cache.

```java
record Glyph(char symbol,String font) {}
class Glyphs {
  private static final java.util.Map<String,Glyph> CACHE=new java.util.concurrent.ConcurrentHashMap<>();
  static Glyph get(char c,String f){ return CACHE.computeIfAbsent(c+":"+f,k->new Glyph(c,f)); }
}
record PlacedGlyph(Glyph glyph,int x,int y) {}
PlacedGlyph a=new PlacedGlyph(Glyphs.get('A',"Serif"),12,30);
```

### Proxy
Stands in for an object to control access, delay loading, or cache. Preserve the same interface and make latency/failure behavior unsurprising.

```java
interface Report { String read(); }
record RealReport(String data) implements Report { public String read(){ return data; } }
class LazyReport implements Report {
  private final java.util.function.Supplier<Report> load; private Report real;
  LazyReport(java.util.function.Supplier<Report> load){ this.load=load; }
  public String read(){ if(real==null) real=load.get(); return real.read(); }
}
```

## Behavioral patterns

### Chain of Responsibility
Passes a request along handlers until handled or rejected. Useful for validation and middleware. Specify what happens when no handler accepts the request.

```java
interface Check { boolean accepts(String s); }
class NotBlank implements Check { public boolean accepts(String s){ return s!=null&&!s.isBlank(); } }
class ContainsAt implements Check { public boolean accepts(String s){ return s!=null&&s.contains("@"); } }
boolean valid(String s, java.util.List<Check> checks) {
  return checks.stream().allMatch(c -> c.accepts(s));
}
```

### Command
Turns an action into an object that can be queued, logged, or undone. Useful for UI actions and job queues. Undo needs enough captured state to reverse safely.

```java
interface Command { void execute(); }
class Lamp { boolean on; void turnOn(){on=true;} }
record TurnOn(Lamp lamp) implements Command { public void execute(){lamp.turnOn();} }
class Button {
  private final Command command; Button(Command c){command=c;}
  void click(){command.execute();}
}
Lamp lamp=new Lamp(); new Button(new TurnOn(lamp)).click();
```

### Interpreter
Represents a small language as expression objects. Useful for simple rules or filters. A large grammar deserves a parser instead of a growing pile of expression classes.

```java
interface Expr { int eval(); }
record NumberExpr(int value) implements Expr { public int eval(){return value;} }
record Add(Expr left,Expr right) implements Expr {
  public int eval(){return left.eval()+right.eval();}
}
int answer=new Add(new NumberExpr(2),new NumberExpr(3)).eval();
```

### Iterator
Traverses a collection without exposing its storage. Java's Iterable and Iterator usually provide the pattern already. Decide how mutation during iteration behaves.

```java
class Countdown implements Iterable<Integer> {
  private final int start; Countdown(int n){start=n;}
  public java.util.Iterator<Integer> iterator() {
    return new java.util.Iterator<>() {
      int n=start;
      public boolean hasNext(){return n>0;}
      public Integer next(){if(!hasNext()) throw new java.util.NoSuchElementException(); return n--;}
    };
  }
}
for (int n : new Countdown(3)) System.out.println(n);
```

### Mediator
Coordinates interactions among peer objects. Useful for a dialog or cohesive workflow. A mediator can become a god object, so split it by responsibility.

```java
class ChatRoom {
  private final java.util.List<Person> people=new java.util.ArrayList<>();
  void join(Person p){people.add(p);}
  void send(Person from,String text){for(Person p:people) if(p!=from) p.receive(from.name+": "+text);}
}
class Person {
  final String name; final ChatRoom room;
  Person(String n,ChatRoom r){name=n;room=r;}
  void say(String s){room.send(this,s);} void receive(String s){System.out.println(s);}
}
```

### Memento
Stores a snapshot so state can be restored without exposing internals. Useful for undo and checkpoints. Snapshots consume memory and can become stale if the model changes.

```java
record Snapshot(String text) {}
class Note {
  private String text="";
  void write(String s){text=s;}
  Snapshot save(){return new Snapshot(text);}
  void restore(Snapshot s){text=s.text();}
}
Note n=new Note(); n.write("draft"); Snapshot saved=n.save(); n.write("changed"); n.restore(saved);
```

### Observer
Notifies subscribers when a subject changes. Useful for UI updates and domain events. Unsubscribe listeners to avoid leaks; define ordering and thread-safety expectations.

```java
class Thermometer {
  private final java.util.List<java.util.function.IntConsumer> listeners=new java.util.ArrayList<>();
  void subscribe(java.util.function.IntConsumer l){listeners.add(l);}
  void set(int degrees){for(var l:java.util.List.copyOf(listeners)) l.accept(degrees);}
}
Thermometer t=new Thermometer(); t.subscribe(c -> System.out.println(c)); t.set(21);
```

### State
Moves state-specific behavior into state objects. Useful for order lifecycles and connections. Keep transition ownership clear; for a tiny state machine, an enum and switch may be simpler.

```java
interface DoorState { void open(Door door); }
class Closed implements DoorState {
  public void open(Door d){System.out.println("opening"); d.state(new Open());}
}
class Open implements DoorState {
  public void open(Door d){System.out.println("already open");}
}
class Door {
  private DoorState state=new Closed(); void state(DoorState s){state=s;}
  void open(){state.open(this);}
}
```

### Strategy
Makes algorithms interchangeable behind one interface. Useful for pricing, sorting, or compression. Select the strategy in a clear place; do not create types for trivial one-line choices.

```java
interface Discount { int apply(int cents); }
class Regular implements Discount { public int apply(int c){return c;} }
class Member implements Discount { public int apply(int c){return c*90/100;} }
record Checkout(Discount discount) { int total(int cents){return discount.apply(cents);} }
int total=new Checkout(new Member()).total(2500);
```

### Template Method
A base class fixes algorithm steps and lets subclasses customize selected steps. Useful for a shared import pipeline. Inheritance couples subclasses to base changes; composition may fit independent variations better.

```java
abstract class Importer {
  public final void run(String file){ validate(file); parse(file); save(); }
  protected void validate(String f){if(f.isBlank()) throw new IllegalArgumentException();}
  protected abstract void parse(String file);
  protected void save(){System.out.println("saved");}
}
class CsvImporter extends Importer {
  protected void parse(String f){System.out.println("parse CSV "+f);}
}
```

### Visitor
Adds operations over a stable object structure without putting each operation into every element. Useful for compiler syntax trees and reports. Adding a new element type forces visitor updates, so it fits stable data models.

```java
interface Shape { <R> R accept(Visitor<R> v); }
record Circle(double radius) implements Shape {
  public <R> R accept(Visitor<R> v){return v.circle(this);}
}
interface Visitor<R> { R circle(Circle c); }
class Area implements Visitor<Double> {
  public Double circle(Circle c){return Math.PI*c.radius()*c.radius();}
}
double area=new Circle(2).accept(new Area());
```

## Quick chooser

- Related product families: Abstract Factory. Many optional construction settings: Builder. Creation delegated to a subtype: Factory Method.
- Interface mismatch: Adapter. Add behavior around an object: Decorator. Simplify a subsystem: Facade. Control access: Proxy.
- Swap an algorithm: Strategy. Notify subscribers: Observer. Queue or record an action: Command. Lifecycle-specific behavior: State.
- For everything else, start with the simplest code that works. A pattern helps when its flexibility is worth its extra classes and indirection.

## Source

See the [repository examples and tests](https://github.com/iluwatar/java-design-patterns) and [[Repository Catalog]].

