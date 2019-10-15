# OptiML

## What are the advantages/disadvantages of embedding OptiML in Scala?
### Advantages
- Fairly easy functional language to use for writing ML languages
- Scala is very pipeline oriented; makes the DSL embedding process nice for implementors
- Runs on the JVM; makes things portable by default

### Disadvantages
- Writing efficient code in the Java Virtual Machine is tricky
- Big language; a lot to learn; need to know Scala, or at least how to set up the environment using JVM
- Crazy syntax magic in Scala that is difficult if you don't know it already

## Describe OptiML's type system. How does it contribute to the goals of the language?
- 3 Types - Vector, Matrix, Graph
- Subtypes (eg image, training set, etc.) allow for optimized code to be created from the expected use cases of Scala (ie common ML algorithm domains)
- Can write polymorphic code that works on all 3 types
- Can make some assumptions in use case & optimize based on these assumptions (i.e. sequential access of data will occur much more frequently than random access)

## Describe OptiML's runtime system. How does it contribute to the goals of the language?
- Uses Delite as runtime system
- Delite will choose whether to run C++, CUDA, or Scala code based on which is fastest
- Numerous other optimizations help create efficient code - user has choice to sacrifice accuracy or determinism for better efficiency
- Delite chooses what piece of hardware to run the algorithm with based on size of dataset and hardware availability

## Does OptiML have (or could it benefit from) OptiML-specific libraries? ...OptiML-specific tool support?
- Yes - though the language is relatively compact, additional libraries could reduce errors in code
- There are only so many ways to implement the most common ML algorithms, so it would make some sense to provide libraries providing access to efficient implementations of these common algorithms.
- As for tool support, given the small size of the language, it makes sense to provide tools (e.g. visualization like that provided by TensorFlow, other compile-time artifacts based on the abstract reasoning possible over the small set of values / data structures / control structures.)
- It would be nice to have tools equivalent to Python's numpy or pandas libraries that help import data, clean data, and look at data so that the users wouldn't have to do it themselves in Scala
- It would also be nice to have some idea of resource consumption and perhaps some capability in resource management

## To what extent is OptiML a DSL?
- OptiML programs are valid Scala programs - this language is essentially a Scala library of datatypes and predefined functions plus a compiler extension. No new syntax is introduced for OptiML. 

## What questions or feedback do you have for the authors?
- Why did the authors choose Scala? R is a more typical choice for Machine Learning, so what are the perks of Scala that made it a better choice?
- Why didn't you evaluate usability?
- How do Machine Learning algorithms written in OptiML compare to Python or R?
- The performance metrics weren't really robust; could have been done much better (not really sufficient to have like 9 programs & take arithmetical means.)
- Sometimes OptiML can't generate algorithms in certain target languages but it's unclear which can't be generated on which language
- It would be nice to have a full run-through of some general use cases from start to finish

 
Manager: 	JhingShe
Ambasador: 	JM
Scribe: 	Jared

 ## What are the advantages/disadvantages of embedding OptiML in Scala?

 * Get to use things that scala has without having to know scala.

 * Has DSL embedding features

 ## Describe OptiML's type system. How does it contribute to the goals of the language?

 * There's matrices, vectors, graphs, numbers.

 * Because operations are restricts to these types, we are well suited to optimize and parallelize. 

 * Memory access patterns are well defined. 

 ## Describe OptiML's runtime system. How does it contribute to the goals of the language?

 * Based on resources it has, the shape and size of the data and the hardware it makes good choices to get better performance.

 * It is able to use Delite. Don't reinvent the wheel. 

 ## Does OptiML have (or could it benefit from) OptiML-specific libraries? ...OptiML-specific tool support?
 
 * It could benefit from common ML libraries, for those algorithms which could be implemented in it.

 ## To what extent is OptiML a DSL?

 * It allows arbitary complicated statements.

 ## What questions or feedback do you have for the authors?

 * Can you do decision trees? Would they be faster?

Benefits of embedding in Scala:
 - Historically used with NLP and ML
 - Steal Scala compiler's optimizations

Disadvantages:
 - Using the entire JVM for a language with a limited #
   of features

Type: 
 - Fundamental base types: Graph, Matrix, Vector
 - All three are very parallelizable
 - ML algorithms are largely made up of these three types

Runtime system:
 - Runtime is able to decide which result 
   will be fastest on given architecture. 

OptiML-specific libraries:
 -  Paper doesn't discuss library support in detail

OptiML a DSL?:
 - Even though it uses Scala's concrete syntax, it can compiled
   differently

Questions:
 - What makes OptiML a DSL and not a framework

