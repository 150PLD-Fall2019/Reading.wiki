# Quasiquotation

## What extra work must the user do when using Quasiquotation as in this paper instead of Quasiquotation as in the Template Haskell paper?

* User must make a parser
* Parser
* Antiqotation support

## What are the advantages and disadvantages of implementing an Embedded DSL by providing a function compile that maps strings into host language code implementing the DSL program?


### Advantages:
* Allows a user to write in a syntax that isn't restricted by Haskell
* Maximally Expressive
* Means you have to write a parser

### Disadvantages:
* Doesn't use Haskell compile-time type-checking 
* Embedded language can't be type-checked until runtime -- Note: could be type-checked at compile time.
* Error messages aren't native
* Have to turn the parsed data into Haskell
* Distant from Host language so don't have hooks back into the object language
* Can include any static analysis you want

## What are the advantages and disadvantages of implementing an Embedded DSL as a combinator library?
### Advantages:
* Works entirely within Haskell, doesn't require additional machinery
** Code reuse, type checking (thanks to Haskell (whichever host language))
* Built-up macros in a language have the advantage of the host language

### Disadvantages:
* Uses Haskell to create many combinators, big potential time-suck, somewhat unintuitive
* Combinators run at run-time - no compile-time type-checking!
* If the DSL syntax is very very different from Haskell, you may need to end up using Haskell anyway (to do/access things that the DSL doesn't have/do)
* No pattern matching
* Lots of weird edge cases may be hard to represent.
* May limit your ability to get the static analysis you want.

## What are the advantages and disadvantages of implementing an Embedded DSL using Quasiquotation vs. the approach taken in Slideshow?
### Advantages
* Flexible - for instance, functions that take n-tuples are possible and type-checked at compile
* Can use original concrete syntax
* Has all the advantages/bonuses that the host language has
* Used combinators in Dr Racket -- really easy to make a language that way
* In Slideshow you get the properties of Dr Racket, e.g. can mutate (could go either way on (dis-)advantage

### Disadvantages
* Unable to utilize pre-existing features such as DrScheme
* Convenient to build off of pre-existing knowledge of language + syntax
* Can't have a new syntax
* Enabling compile-time code increases compile times

## What are the advantages and disadvantages of implementing a DSL using Quasiquotation vs. developing a stand-alone DSL?
### Advantages
* Don't have to build the compiler from ground up
* Inherit useful features from host language - e.g. type checking, various data structures
* Don't need to think in another language
* Can run code at any time (ex. Graphics code has to run code at startup)
* Nice to have a compiler
* Nice to write in a single file
### Disadvantages
* Not as lightweight as standalone DSL
* A standalone DSL is much more work to accomplish
* Can be harder to incorporate into a larger project
* Hard to write a compiler

Ambassador: Maddie
Manager: Long
Scribe: Jared


Q1: The user has to write a parser. That’s an extra burden.

Q2: The user doesn’t have to know anything beyond the DSL syntax to use the language. It lowers the burden of entry. 

Q4: Slideshow style DSLs allow reuse of scheme syntax and features, but cannot escape the syntax of the host language.

Q5: Standalone DSLs can leverage optimization advantages that the host language has for free, instead of having to develop them on their own. 

Quasiquotation allows you to bootstrap a DSL faster than doing the entire process standalone on your own.

Standalone DSLs may have more advantages for nuanced domain-specific optimization. 
