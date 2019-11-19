Welcome to the Reading wiki!

### Special Topics Class Topics

Matthew Harrison - Befunge Case Study - Compiling Self-Modifying Code
- Befunge is a language designed with the goal of being as hard as possible to compile. This is due to its unique control flow, which works in two dimensions and can be redirected using <,>,^,v, and ? characters. Additionally, the language includes a command to modify the code, which combined with the built-in randomness of some other commands, leads to extremely unpredictable code. I will explore how to write a compiler for a language that is designed to be difficult to compile.

Harrison Kaiser - Elm Language - A look at a DSL's evolution over time
- Elm is a programming language which compiles to JavaScript and is designed specifically for building web applications. Of interest to us is the ability of the language to change over time. Both in the syntax and evaluation model Elm has changed in response to real-world use as opposed to cool new ideas. The results of this kind of design have a deep downstream effect on the software ecosystem.  

Jingqi Yang - Bootstrapping and Compiler-Compilers
- Bootstrapping is the technique of having a compiler written in the language that it compiles. The original compiler must've been written in another language first. For example, the Scala compiler was originally written in Java, and now it is written in Scala. A question that comes up is, what is the advantage of having a compiler written in the language it compiles, versus written in another language? As for compiler-compilers of DSLs that don't have the range of functionality to be its own compiler, there also exist frameworks for generating compilers for embedded DSLs in specific host languages. For example, [Alchemy](http://delivery.acm.org/10.1145/3360000/3359520/gpce19main-p25-p.pdf?ip=130.64.25.57&id=3359520&acc=OPEN&key=AA86BE8B6928DDC7%2E4579F4D1C4C67060%2E4D4702B0C3E38B35%2E6D218144511F3437&__acm__=1574139431_ab6d91d56a36f11122204f76a8782f86) is a language workbench that generates compilers for DSLs embedded in Scala.