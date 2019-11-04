# Frenetic

## What abstractions and features does Frenetic provide?

Abstraction
- an interface on top of OpenFlow/NOX
- hardware independent
- single tier programming in a 2-tier system
- automatically detects race conditions

Feature
- composability
- querying, policy management

- Composable
- Query syntax
- High-level filtering
- Packet forwarding (flood/controller)
- Race-free

## What features of the language contribute to compositionality?

- Provides a set of combinators for queries
- Being functional 👍
- Rules didn't intefere with each other
- Read-only view of network
- Similar ideas to SQL
- Note that Frenetic and OpenFlow don't inter-compose (unlike C and assembly)

## What features of the language contribute to a race-free semantics?

- Frenetic squashes extraneous packets, which is something Nox cannot do as it does not have the semantic information Frenetic does

- Event streams

## What is Frenetic's cost model? What features of the language enable this cost model?

## How did the authors evaluate their language? How could the evaluation be improved?

- They could have had someone not on the team try to write something in the language (novice, someone in the field, literally anybody else)
- They did some benchmarking: pretty middle of the road compared to other languages; better than NOX
- Didn't compare themselves to any other languages in the domain
- implemented programs in both Frenetic and Nox, and compared them based on benchmarks
- used different packet policies to benchmark
- evaluate usability through lines of code, although subjective


## What are the advantages and disadvantages of embedding Frenetic in Python?

### Advantages

- It's Python! 🤢🤮
- Familiar syntax
- Good use of OOP design
- It promotes adoption.
- It promotes adoption.

### Disadvantages

- It's Python! 🤢🤮
- (Potentially) slow
- No static analysis
- It seems no avoiding overhead of Python as the controller (NOTE: Modern Frenetic can target native machine code via OCAML)

## Describe Frenetic's runtime system? Which goals does it contribute to, and how?

- Frenetic is on top of Nox, and compiles down to Nox
- The runtime system seems to be an intermediary between Frenetic and Nox


- Contributes to dealing with potential race conditions (e.g. with event streams)

## Do you think it is easier to write programs in Frenetic than Nox? Why or why not?

- Yes; the abstractions are much clearer and match our cognitive models of network programming better. Though this is subjective, since it might be necessary to have the low-level control of OpenFlow & Nox
- ability to compose might scare people more than other languages
- Frenetic abstracts away 2-tier structure
- Less verbose than Nox
- We may be trading off speed (ie when using wildcard rules) and expressibility
