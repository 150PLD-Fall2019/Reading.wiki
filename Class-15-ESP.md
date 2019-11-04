# ESP
## What are event-driven state machines and how do they work? Why are they used to program firmware and why are they difficult to represent in general purpose C code?
- Event-driven state machines have different "states". When an event occurs, a process runs and moves the program from one state to another. 
- Each state also has the ability to block.
- This coding model matches the expected behavior of various devices - i.e. doing some behavior until something happens to imply that a change of behavior is necessary. Also, this is a way to create efficient programs that don't require many resources (computational power, memory) to run.
- C has numerous disadvantages for running event-driven state machines. For one, the manual memory management in C makes it difficult to create code without memory errors. The programmer must know exactly where to free memory. C code also gets fragmented across the different states. C programs often have hard-coded optimizations built across the different states, which serves to further complicate the code. 
 
## What are the advantages and disadvantages of adopting a C-like syntax?
### Advantages
- Programmers working in this domain are used to C
- C is imperative
### Disadvantages 
- C lacks pattern matching
- Users may accidentally code in C accidentally

## Describe ESP's type system. How does it contribute to the goals of the language? Is the language type safe ? Why or why not?
- Basic types and records
- Type inferencing, seems kind of functional
- Less code is needed to dissect types because union allows for pattern matching
- It is type safe to a certain extent. It uses dispatch and pattern matching 
- “All processes and channels are known at compile time”(312)

## Does ESP have a runtime system? If so, what does it do?
- ESP's runtime system is a result of compiling to C code, the result of which is then compiled, producing an overall runtime system for the ESP and C code. ESP does not have a runtime separate from the C runtime. 

- As an aside, it's hard to think of DSLs that don't have a run-time. They all have a reason to exist, and therefore, some sort of product. It would interesting to classify DSLs based on the sort of run-times they have. Also, a DSL may have more than one possible "type?" of runtime, for instance, ESP generated code that could be verified and/or run.

## Does ESP have or could it benefit from ESP-specific libraries? Explain.

## To what extend is ESP a DSL?
- Very much a DSL
- Very not general purpose, no functions just processes
- Very specific domain

## Why does ESP translate a high-level representation of ESP programs into SPIN rather than a lower-level version that arises through the ESP compilation process?
- They are translating the AST into a verifier that can much more quickly catch bugs
- Less states to deal with

## Why does the ESP compiler perform standard compiler optimizations like dead-code elimination when the resulting C code is going to be passed to a C compiler?

- There is higher level information that allows for analyses that cannot be done on the code that the C compiler sees.

Jared: Scribe
Mert: Amb
Patrick: Amb
Remy: Manager

### What are event driven state machines and how do they work? Why are they used to program firmware?

*	Messages change state in the DFA. (Possibly NFA)
*	Devices with limited performance require high performance code.
*	Concurrent code gets interleaved with logic code and it’s hard to reason about.
*	Allow separation of concerns. 

### What are the advantages and disadvantages of a c-like syntax?

*	People only code firmware in C because of performance and site optimizations
*	User familiarity with C. No one is going to be in the job and not know C. 
*	Existing code base / implementations of tools
*	Most control over devices.

### Describe ESP type system. How does it contribute to the goals of the language? Is it type safe?

*	Type safe.
*	Because they take away your ability to talk about pointers it makes it easier.
*	Group began /rant about javascript with other group at this point.

### Does ESP have a runtime system?

*	No. Just gives you C and something for SPIN.

### Does ESP or could it benefit from ESP specific libraries?

*	I don’t think so. Maintain the abstraction. 
*	Group /rant restarted about javascript. 
*	Another group joined /rant about javascript. 


### To what extent is ESP a DSL?

*	Yes. It lets you do less work. It generates two different things (C, and SPIN). 
*	It’s more of a DSL than LATTE and OPTIML.
*	The abstraction takes things away.

### Why does ESP translated high level stuff to SPIN? 

*	Low level stuff would cause state space explosion and would make SPIN unable to check things.

### Why does ESP complier perform standard compiler optimization when the code is already going to be passed to a C compiler? 

*	To make it easier to SPIN? 
