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
* 

## What are the advantages and disadvantages of implementing an Embedded DSL using quasiquotation vs. the approach taken in Slideshow?
### Advantages
* Flexible - for instance, functions that take n-tuples are possible and type-checked at compile
* Can use original concrete syntax
### Disadvantages
* Unable to utilize pre-existing features such as DrScheme

## What are the advantages and disadvantages of implementing a DSL using quasiquotation vs. developing a stand-alone DSL?
