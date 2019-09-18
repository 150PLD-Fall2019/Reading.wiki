# Template Haskell Class Discussion

## Errata

Running list of typos / errors found in the Template Haskell paper:

- Second column of page one, first bullet point under the heading regarding the synthesis of previous work: "The representation of code by an ordinary algebraic datatype makes it possible **to** use Haskell’s existing mechanisms..." (the 'to' is missing in the paper)
- Second column of page six, directly below the `cross2e` example: "This **usees** the quasi-quote notation for patterns..." (misspelling of 'uses')


# Small Group Discussion

## Advantages/Disadvantages of same language for compile time and run time

### Advantages: 
- Language is easy to pick up
- Can be easy to swap between compile-time and run-time code (if using quasi-quote notation)
- The program writer is already writing in the original language so they are guaranteed to know how to write the same language when meta-programming

### Disadvantages: 
- Blurs line between meta-programming/programming - programmers need to think about the function in both contexts
- Reuses syntax (i.e. $)
- Compiler may not terminate due to evaluation of arbitrary code
- Non-termination at compile-time is more difficult to debug than non-termination at run-time
- Compilation process now more difficult to understand

## Three layers of Template Haskell/Relations between them
- Compiling - State of normal compilation
- Bracket - State of compiling code within bracket quotes
- Splicing - State entered when encountering escape within quasi-quotes

- Layer 1: ADTs for Haskell syntax and the `Q` (quotation) monad
- Layer 2: Smart constructors for lifting syntax into the monad
- Layer 3: Quasi-quote notation

### Advantages/Disadvantages of using each layer

Layers 2 and 3 are convenient notation for accessing the low-level representation of layer 1. Layer 1 is verbose and complicated to get right, but allows fine-grained control. Layer 2 removes some of the verbosity and complexity of acting on the ADTs and `Q` monad directly, but is still only a thin layer over the ADT representation of Haskell syntax. Layer 3 is the most convenient syntax, but it is not as expressive as the other layers since it uses ordinary concrete Haskell syntax.

## What does the type of `sel` say about generated code? What doesn't it say? Could it be more precise? Why/Why not?

### What it says

The type of `sel` tells us that it must be given two `Int`s, and from these it will produce an `Expr`.

### What it doesn't say

There is no guarantee in the type of `sel` that the `Expr` produced is correct or meaningful - this would require a much more expressive type system.

### Precision

The type could be made more precise by using a type for positive integers rather than `Int`, but beyond this, the expressiveness of the Haskell type system would need to be increased (e.g. with dependent types) in order to restrict the produced `Expr`, since the type of the resulting Expr would depend on sel's arguments.

## Ensuring Lexical Scoping