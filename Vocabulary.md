* dsl
  * Domain Specific Language
* library
  * A collection of code packaged together to provide a cohesive functionality, but in the representation of some language.

* Lift
  * A class with the function lift that allows a programmer to raise a type of their choice into an expression. This is required when a variable x is bound in quasi quotes but not the at the top level and gives the variable a type constraint of the chosen type. 

* Typeclass
  * A specification of methods a datatype must offer to be included in the class. For example: Typeclass Mammal: warm-blooded, internally-gestating. 

* Program Reification
  * Saving the internal structure of a program during compiling.

* Parametric polymorphism
  * A way to write a function or data type such that it can handle and/or operate on values without depending on their type.

* Syntax construction functions
 lam, var, tup, etc. (for examples see cross2a, cross2b examples from the paper)

* Parametric Polymorphism
  * An implementation of generics (over types) that allows the programmer to implement a generic function once, independent of the parameterized type. This is in contrast to ad hoc polymorphism, where a function of a single name may have many implementations based on the type of the generic parameter.

* Conditional Compilation
  * allows different code to be generated when different parameters are provided when compiled (ie: #if macro in C)

* Quasi Quotations 
  * Notates metaprogram code
  * [| ... |]

* Abstract Data Types
  * A type formed by the combination of other types (in Haskell specifically, ADT are product types)
  * Ex: data Tree = Empty
          | Leaf Int
          | Node Tree Tree
  * Ex: data Suit = Spades | Hearts | Diamonds | Clubs

* Ad-hoc Polymorphism
  * When a value (one single name) can adopt different types, if it has been implemented for those types