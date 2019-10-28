# ESP
## What are event-driven state machines and how do they work? Why are they used to program firmware and why are they difficult to represent in general purpose C code?
- Event-driven state machines have different "states". When an event occurs, a process runs and moves the program from one state to another. 
- 
 
## What are the advantages and disadvantages of adopting a C-like syntax?
### Advantages
- Programmers working in this domain are used to C
- C is imperative
### Disadvantages 
- C lacks pattern matching

## Describe ESP's type system. How does it contribute to the goals of the language? Is the language type safe ? Why or why not?

## Does ESP have a runtime system? If so, what does it do?
- ESP's runtime system is a result of compiling to C code, the result of which is then compiled, producing an overall runtime system for the ESP and C code. ESP does not have a runtime separate from the C runtime. 

## Does ESP have or could it benefit from ESP-specific libraries? Explain.

## To what extend is ESP a DSL?

## Why does ESP translate a high-level representation of ESP programs into SPIN rather than a lower-level version that arises through the ESP compilation process?

## Why does the ESP compiler perform standard compiler optimizations like dead-code elimination when the resulting C code is going to be passed to a C compiler?