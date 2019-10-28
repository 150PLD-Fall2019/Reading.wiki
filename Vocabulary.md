# Course Vocabulary

## Programming Language Design

- DSL

  Domain Specific Language; a programming language specialized to be used in
    a particular application domain

- Library

  A collection of code packaged together to provide a cohesive functionality, but in the representation of some language.

## Functional Programming / Type Systems

- Typeclass

  A specification of methods a datatype must offer to be included in the class. For example:

  ```haskell
  class Mammal a where
    isWarmBlooded :: a -> Bool
    isInternallyGestating :: a -> Bool
  ```

- Parametric Polymorphism
  An implementation of generics (over types) that allows the programmer to implement a generic function once, independent of the parameterized type. This is in contrast to ad hoc polymorphism, where a function of a single name may have many implementations based on the type of the generic parameter.

- Algebraic Data Types

  A type formed by the combination of other types, via applications of _products_ and _sums_. For example:

  ```haskell
  data BinTree a = Empty
                 | Node a (BinTree a) (BinTree a)
  ```

  Or:

  ```haskell
  data Suit = Spades | Hearts | Diamonds | Clubs
  ```

- Ad-hoc Polymorphism

  When a value (one single name) can inhabit different types, if it has been implemented for those types

## Haskell/General Metaprogramming & Code Generation

- Lift

  A class with the function lift that allows a programmer to raise a type of their choice into an expression. This is required when a variable `x` is bound in quasiquotes but not the at the top level and gives the variable a type constraint of the chosen type.

- Program Reification

  Saving the internal structure of a program during compilation.

- Syntax construction functions

  `lam`, `var`, `tup`, etc. (for examples see cross2a, cross2b examples from the paper). Used as smart constructors for the various types
  exported by Template Haskell.

- Conditional Compilation

  Allows different code to be generated when different parameters are provided when compiled (i.e. the `#if` macro in C)

- QuasiQuotation

  Denotes metaprogram code with Oxford brackets, specifying a particular
  set of parsers to use. Written:

  ```haskell
  [lang| ... |]
  ```

  Without `lang`, the above will accept Haskell syntax and place the
  Template Haskell representation into the `Q` monad.
