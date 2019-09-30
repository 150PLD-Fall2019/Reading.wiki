# Quasiquotation

## What extra work must the user do when using quasiquotation as in this paper instead of quasiquotation as in the Template Haskell paper?

* User must make a parser

## What are the advantages and disadvantages of implemting an Embedded DSL by providing a function compile that maps strings into host language code implementing the DSL program?

### Advantages:
* Allows a user to write in a syntax that isn't restricted by Haskell

### Disadvantages:
* Doesn't use Haskell compile-time type-checking 
** Embedded language can't be type-checked until runtime

## What are the advantages and disadvantages of implementing an Embedded DSL as a combinator library?
### Advantages:
* Works entirely within Haskell, doesn't require additional machinery
** Code reuse, typechecking (thanks to Haskell (whichever host language))
### Disadvantages:
* Uses Haskell to create many combinators, big potential time-suck, somewhat unintuitive
* Combinators run at run-time - no compile-time type-checking!
* If the DSL syntax is very very different from Haskell, you may need to end up using Haskell anyway (to do/access things that the DSL doesn't have/do)

## What are the advantages and disadvantages of implementing an Embedded DSL using quasiquotation vs. the approach taken in Slideshow?
### Advantages
* Flexible - for instance, functions that take n-tuples are possible and type-checked at compile
* Can use original concrete syntax
* Has all the advantages/bonuses that the host language has
### Disadvantages
* Unable to utilize pre-existing features such as DrScheme
* Convenient to build off of pre-existing knowledge of language + syntax
* Can't have a new syntax

## What are the advantages and disadvantages of implementing a DSL using quasiquotation vs. developing a stand-alone DSL?
### Advantages
* Don't have to build compiler from ground up
* Inherit useful features from host language - e.g. type checking, various data structures
* Don't need to think in another language
### Disadvantages
* Not as lightweight as standalone DSL
* A standalone DSL is much more work to accomplish