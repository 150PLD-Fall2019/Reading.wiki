# Advanced Functional Programming

## Dependent Types and Type-Level Programming

### Summary

**Dependent types** are types which can depend on values. Typically, things at the type-level and things at the value-level are kept distinct: As soon as checking the equality of values is lifted to the type-level of our programs, we are at risk of having an undecidable type system (since, without the appropriate restrictions, this is equivalent to deciding whether two programs produce the same result.) The trade-off is that we now have the capacity to embed very interesting properties in our types, such as the fact that the length of the vector returned by append is the sum of the lengths of the input vectors (we’ll go through this example in Haskell!)

### A Little Theory

There is deep and interesting theory behind dependent types, namely **intuitionistic type theory** which uses dependent types to encode the logical quantifiers “for all” and “there exists” as an extension of classical intuitionistic logic. In order to keep our eyes from melting out of our heads at the logic systems behind this powerful programming tool, we’ll stick to a pragmatic overview that can be applied immediately to writing programs. 

As a quick peek at the theory, though, there are essentially only two new types to consider: π-types and ∑-types, corresponding to dependent functions (function types where the return **type** varies with the argument **value**) and dependent pairs (tuple types where the right projection’s **type** can depend on the left projection’s **value**), respectively. If this doesn’t make a whole lot of sense, that’s OK! It took me forever to internalize this idea, and seeing some code should help.

### Some Code

For an example program using type-level programming in Haskell with lots of comments explaining what's going on, check out [this repository I created.](https://github.com/ChrisEPhifer/dependent-haskell-demo). This is a regular old `stack` project, but there's nothing interesting in `Main.hs`. I recommend playing with the project via `stack repl`, and turning on the `DataKinds` extension with `:set -XDataKinds`.

## Lenses

## Monad Transformers