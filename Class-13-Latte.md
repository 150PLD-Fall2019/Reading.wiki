# Latte


## How is Latte embedded in Julia?
- Latte seems to be basically just a Julia library
- It is implemented as an “extension” to Julia (adding syntax to the host language); “embedding” would be if you DSL’s compile time can interact with the host’s compiler


## Describe Latte’s type system. How does it contribute to the goals of the language?
- Wanted new syntax to match the terminology used in DNN (neuron, ensemble, etc.)

## Describe Latte’s compiler. How does it contribute to the goals of the language?
- Does static analysis to apply optimizations (which need to be done at compile time, aka out of scope for a simple library implementation)

## Describe Latte’s runtime system. how does it contribute to the goals of the language?
- data parallelism

## How did Latte’s authors evaluate Latte? Is it enough to convince a user to use Latte?
- They evaluated their DSL on Intel hardware with certain benchmarks
- Doesn't really seem to be enough to convince anyone, as no one really uses it
    - What’s more, they evaluated their DSL on their own hardware and made the language optimised for a very niche subset of hardware (Intel Xeon Phi being used in a supercomputer)

## Compare and contrast Latte and OptiML. Do they solve similar problems? Why would I use one over the other?

*OptiML:*
- Has new datatypes for the language
- Optimized according to the hardware (determined at compile time)
- JVM (Java)

*Latte:*
- Targeting supercomputers (which aren’t running Java)
- Host language: Julia (as opposed to Scala for OptiML)

## Do they solve similar problems?
- Yes, however OptiML is more general use than Latte

## Why would I use one over the other?
- *Use Latte:* 
- If you already have Julia/C++ code
- If you’re writing code for a supercomputer
- If you want to make/use DNNs

*Use OptiML:* 
- If you want a language which can optimise ML code for hardware
- It is more general-purpose than Latte










