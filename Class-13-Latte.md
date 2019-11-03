# Latte


## How is Latte embedded in Julia?
- Latte seems to be basically just a Julia library
- Specifically it is built on top of the parallel accelerator Julia package
- It is implemented as an “extension” to Julia (adding syntax to the host language); “embedding” would be if you DSL’s compile time can interact with the host’s compiler
- Latte does more than (most) libraries, because it has a role in the compilation phase of the code. It optimizations computations based on the hardware.

## Describe Latte’s type system. How does it contribute to the goals of the language?
- Wanted new syntax to match the terminology used in DNN (neuron, ensemble, etc.)
- The use of "ensembles" in the type system may detract from the simplicity of the type system, because it is not immediately clear how they relate to layers (eg. could they talked about abstract layers, in the same way that they talk about abstract neurons?)

## Describe Latte’s compiler. How does it contribute to the goals of the language?
- Does static analysis to apply optimizations (which need to be done at compile time, aka out of scope for a simple library implementation)

## Describe Latte’s runtime system. how does it contribute to the goals of the language?
- data parallelism
- this is achieved through fancy Intel processors, as Latte is optimized for those processors

## How did Latte’s authors evaluate Latte? Is it enough to convince a user to use Latte?
- They evaluated their DSL on Intel hardware with certain benchmarks
- Doesn't really seem to be enough to convince anyone, as no one really uses it
    - What’s more, they evaluated their DSL on their own hardware and made the language optimised for a very niche subset of hardware (Intel Xeon Phi being used in a supercomputer)
- On the other hand, most other papers evaluated their languages on a single piece of hardware, so it is in keeping with the field standards.
- They didn't concretely test the usability of their language, from a user's standpoint.
- This lack of evaluation of usability is consistent with their failure to specify who the users are supposed to be

## Compare and contrast Latte and OptiML. Do they solve similar problems? Why would I use one over the other?

*OptiML:*
- Has new datatypes for the language
- Optimized according to the hardware (determined at compile time)
- JVM (Java)

*Latte:*
- Targeting supercomputers (which aren’t running Java)
    - [Note: They seem to be targeting accelerators rather than supercomputers, and their purpose is to adapt the output code based on available hardware]
- Host language: Julia (as opposed to Scala for OptiML)

## Do they solve similar problems?
- Yes, however OptiML is more general use than Latte, in that it can implement other ML algorithms besides neural networks

## Why would I use one over the other?
- *Use Latte:* 
- If you already have Julia/C++ code
- If you’re writing code for a supercomputer
- If you want to make/use DNNs

*Use OptiML:* 
- If you want a language which can optimise ML code for hardware
- It is more general-purpose than Latte





# Latte Analysis
- How is Latte embedded in Julia?

Is Latte really a language?
 
   Uses Julia syntax

   A few ADTs are supplied, but the user has to do everything themselves

   Requires users to be familiar with Julia already

   Compared to OptiML where front end was tailored to backend,
     Latte doesn't restrict users as much
    
- Latte's type system
   Provides abstraction for neural networks

   More specific than general purpose type system, 
     allows for further optimization
   
- Latte's compiler 

   Language doesn't provide benefits outside of compiler optimizations

   Not leveraging potential users' prior knowledge about ML implementations

- Latte's runtime system

   Does the user have control over the runtime? 

   NPI for cross-cluster data parallelism, didn't go into detail
      
- Evaluation of Latte

   They could have compared Latte performance to a GPU

      Show something that alternatives can't do that Latte can

      Not sold on using Latte over another library 

   Lack of user studies in evaluation 

   Didn't explain how they got results of workloads

   Lacked details about their testing model, were the results from
     training or classification? (not enough details to reproduce results)

   First mover advantage - hard for newcomers like Latte to compete with
     incubments

   Python sk provides an "all-in-one" solution, researcher only needs to learn
     Python

   Compare to another Julia solution and Caffe, why not compare to Python? 

   How does Latte convince potential users to "jump ship"?   

- Latte compared to OptiML

   OptiML compares to C++ and MatLab - real alternatives in the ML space

   Solving similar problems of describing ML models and abstracting 
     implementations

   OptiML more general, can do other stuff like k-nearest neighbors

   OptiML more powerful due to lightweight modular staging (all metaprogramming)
     
   
    



