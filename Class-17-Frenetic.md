# Frenetic

## What abstractions and features does Frenetic provide?

* Lambdas and lambda composition
   * λhaters.dab haters
* Provides abstraction from composition
* Doesn't provide pattern matching that isn't in OpenFlow
* Frenetic Query Syntax can also be used to analyze runtime behavior of Frenetic program
- High-level filtering
- Packet forwarding (flood/controller)
- Race-free

## What features of the language contribute to compositionality?

- Provides a set of combinators for queries
- Being functional 😍😍😍
- Rules didn't intefere with each other
- Read-only view of network
- Similar ideas to SQL
- Note that Frenetic and OpenFlow don't inter-compose (unlike C and assembly)

## What features of the language contribute to a race-free semantics?

- Frenetic squashes extraneous packets, which is something Nox cannot do as it does not have the semantic information Frenetic does
- Provides functional reactive programming
- Event streams

## What is Frenetic's cost model? What features of the language enable this cost model?

They use the phrase cost model four times and discuss briefly having one for their query language. Beyond that....

## How did the authors evaluate their language? How could the evaluation be improved?

- They could have had someone not on the team try to write something in the language (novice, someone in the field, literally anybody else)
- They did some benchmarking: pretty middle of the road compared to other languages; better than NOX
- Didn't compare themselves to any other languages in the domain
- As experts in the field, their satisfaction is worth more than most.

## What are the advantages and disadvantages of embedding Frenetic in Python?

### Advantages

- It's Python! 🤢🤮
- Familiar syntax
- Good use of OOP design
- It promotes adoption.
- It promotes adoption.
- High-level
- Cross-platform
- Don't care about hardware
- Python scripting is pseudocodey
- Can cause issues with speed (as the switch to OCaml shows)

### Disadvantages

- It's Python! 🤢🤮
- (Potentially) slow
- No static analysis
- It seems no avoiding overhead of Python as the controller (NOTE: Modern Frenetic can target native machine code via OCAML)

## Describe Frenetic's runtime system? Which goals does it contribute to, and how?

- Contributes to dealing with potential race conditions (e.g. with event streams) 🏃‍♀️

## Do you think it is easier to write programs in Frenetic than Nox? Why or why not?

- Yes; the abstractions are much clearer and match our cognitive models of network programming better. Though this is subjective, since it might be necessary to have the low-level control of OpenFlow & Nox
- Easier in some respects; syntax certainly more readable and easier to write. Easier to compose rules together.
- Does this come at a cost? It's easier, but maybe there's a reason it's harder to do this in NOX. Maybe quite a bit slower in Frenetic?