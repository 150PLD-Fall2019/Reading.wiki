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