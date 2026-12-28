---
tags:
  - design-pattern
  - java
  - virtual-machines
  - bytecode
---
# Bytecode

Encodes behavior as compact instructions for a small virtual machine. Instead of hard-coding every behavior, programs can be data interpreted by an execution engine.

~~~~java
enum Op { PUSH, ADD, PRINT }
record Instruction(Op op,int operand) {}
final class Machine {
  void run(java.util.List<Instruction> code) {
    var stack=new java.util.ArrayDeque<Integer>();
    for(var i:code) switch(i.op()) {
      case PUSH -> stack.push(i.operand());
      case ADD -> stack.push(stack.pop()+stack.pop());
      case PRINT -> System.out.println(stack.pop());
    }
  }
}
~~~~

Useful for scripting, rule engines, or game behavior. Benefits: compact programs and controlled execution. Pitfalls: instruction validation, debugging, and type safety become your responsibility. Do not invent a VM when ordinary functions suffice.

**Repository example:** [bytecode](https://github.com/iluwatar/java-design-patterns/tree/master/bytecode).

## Define a small instruction language

Bytecode represents operations as compact instructions for an interpreter or virtual machine. A stack machine might process `PUSH 2`, `PUSH 3`, `ADD` and leave `5` on its stack. Each instruction has a defined effect on machine state:

~~~~java
sealed interface Instruction permits Push, Add {}
record Push(int value) implements Instruction {}
record Add() implements Instruction {}
~~~~

Use bytecode for a small scripting language, expression evaluator, or portable execution format. A real VM needs instruction encoding, control flow, validation, and versioning. It is a substantial project, not a shortcut. Never execute untrusted instructions without limits on memory, instruction count, and accessible operations. A stack machine is easy to teach; production VMs need verification and often optimization.
