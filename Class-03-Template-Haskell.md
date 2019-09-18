# Template Haskell Class Discussion

## Elif's notes
Question 1: adv and disadv of having the lang that executes at compile and run times. 
===========

Advantage:
a lot easier to use existing libraries and programming skills 

Disadvantages: 
—> Anything you can do in the normal langauge ssuch as deleting the entire file system you can also do here
—> Additional source of compilation error, ex, nontermination error - which tend to be harder to debug than runtime errors 
because you now the base language you have a metal of how that language operates and ewhen ur using metaprogrammign you might find yourself introducing errors because you can’t context swith - am i programming or am i meta-programming 
—> since you’re using the same language, when haskell changes, you have to go back and make sure that the changes in haskell don’t break your template haskell code. 
 (could be an advantage) 
—> it can be unclear what kind of programming you’re doing — ex: a method that doesn’t have dollar sign or quotations but still can only run at compile time. ex: calling a template fnc. 



Question2 - 3 layers of template haskell
========================================

Bottom layer: algebraic data construction in the Q monad which gives you full expressive power
Middle layer: smart constructors
Topmost layer: the quasi quotation —> you can use the actual concrete Haskell syntax 

quoting the paper: “increasing level of brevity and decreasing level of power” 

one thing that the paper says you cant do is sel() “select for tuples”
a metaprogram that we can’t write in the syntax of quasi quotes. 
everything you can do in quasi quotation (high level) you can do in low-level(Q monad) 
parallel:  C and assembly // quasi quotation and Q monad

Question3 
=======
Type of Expr is not reflected by this type. we thought that we know nothing about type of Expr since it’s in the Q monad and we can do anything with it. 
Output is opaque - it’s an arbitrary expression in the Q monad. 
Note= Expr can be type annotated but is not enforced by the template haskell code mechanisms, but it is enforced by the user - “phantom type”

In class question: can we qualify these by saying “this doesn’t use IO” 
—> the q monad does not offer that granularity

Question by Kathleen : how would specifying types would be limiting = the type depends on the value!!!! type systems are generally constructed such that types never depend on values. 

We’re talking about a “dependent-type system”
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