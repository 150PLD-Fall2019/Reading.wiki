Welcome to the Reading wiki!

### Special Topics Class Topics

David Zabner, Jared Chandler - SQL and DSLs for Data management
- SQL is a domain specific language for performing queries over relational databases
- Active Record is a model for managing data at the application layer in Ruby which one could claim is a DSL
- Ecto is a model for managing data at the application layer in Elixir which one could claim is a DSL
- Lync is a syntactic sugar with static analysis for writing first class queries in .NET languages (e.g. C#, F#). 

Patrick Wolfe - Usability and User Testing
- We have talked about usability and user testing in this class as evaluation methods for our DSLs. 
- What would these look like?
- Would probably entail us looking at an excerpt from [Rapid Contextual Design](https://dl.acm.org/citation.cfm?id=2891404) and possibly designing a user study for our language(s) as a group and asking what we would measure. 

Elif Olmez - Advanced Functional Programming (Haskell) Topics
- [GADTs](http://dev.stephendiehl.com/hask/#gadts-1)
- [Finally Tagless form (from the Hakaru paper)](http://okmij.org/ftp/tagless-final/index.html)
- Matt would add:
  - [Monad Transformers](http://dev.stephendiehl.com/hask/#monad-transformers)
  - [Dependent Types using DataKinds Language Extension](http://dev.stephendiehl.com/hask/#data-kinds)


Matthew Harrison - Befunge Case Study - Compiling Self-Modifying Code
- Befunge is a language designed with the goal of being as hard as possible to compile. This is due to its unique control flow, which works in two dimensions and can be redirected using <,>,^,v, and ? characters. Additionally, the language includes a command to modify the code, which combined with the built-in randomness of some other commands, leads to extremely unpredictable code. I will explore how to write a compiler for a language that is designed to be difficult to compile.
- [compiler documentation] (https://github.com/adrianton3/befunjit)
- [blog] (https://adrianton3.github.io/blog/art/just-in-time-befunge/just-in-time-befunge)
- [visualizer] (http://adrianton3.github.io/befunjit/demos/visualizer-lazy/visualizer.html)
- 2>:3g" "-!v\  g30          <
 |!`"O":+1_:.:03p>03g+:"O"`|
 @               ^  p3\" ":<
2 234567890123456789012345678901234567890123456789012345678901234567890123456789

Harrison Kaiser - Elm Language - A look at a DSL's evolution over time
- Elm is a programming language which compiles to JavaScript and is designed specifically for building web applications. Of interest to us is the ability of the language to change over time. Both in the syntax and evaluation model Elm has changed in response to real-world use as opposed to cool new ideas. The results of this kind of design have a deep downstream effect on the software ecosystem.  

Jingqi Yang - Bootstrapping and Compiler-Compilers
- Bootstrapping is the technique of having a compiler written in the language that it compiles. The original compiler must've been written in another language first. For example, the Scala compiler was originally written in Java, and now it is written in Scala. A question that comes up is, what is the advantage of having a compiler written in the language it compiles, versus written in another language? As for compiler-compilers of DSLs that don't have the range of functionality to be its own compiler, there also exist frameworks for generating compilers for embedded DSLs in specific host languages. For example, [Alchemy](http://delivery.acm.org/10.1145/3360000/3359520/gpce19main-p25-p.pdf?ip=130.64.25.57&id=3359520&acc=OPEN&key=AA86BE8B6928DDC7%2E4579F4D1C4C67060%2E4D4702B0C3E38B35%2E6D218144511F3437&__acm__=1574139431_ab6d91d56a36f11122204f76a8782f86) is a language workbench that generates compilers for DSLs embedded in Scala.