Bootstrapping is when a the compiler for a programming language is written in
that programming language.  

Fucking How?
* There are a few ways this can be done.
* A very common way is to write a compiler for a small subset of your language in another language. For instance, if we were writing a language called Snake, and we wanted to write a compiler for Snake in Snake, we might first write a compiler for a smaller subset of the language (we can call it Snek) in another language, like C. Now, we can write a compiler for Snek in Snek, compile it with our compiler written in C, and now we have the machine code of a Snek program that can compile other Snek programs (including itself). From there, we can add language features to Snek until we've fleshed it out to be Snake.
* Another way to do this is to write an interpreter for Snake in some other language. Then, write a compiler for Snake in Snake, run it on itself, and use the interpreter to run the version that is doing the compiling. Now you have machine code compiled from Snake that compiles Snake programs.
* A much more time-consuming and big-brain method is to write the compiler for Snake in Snake, and then hand-compile it to Assembly from Snake (most likely in a non-optimized way). Now you have a binary that will compile Snake programs. Compile your compiler with that machine code, and boom you got a compiler, baby.  

Fucking Why?
* The biggest reason is because it is a non-trivial example of a program written in your language (this is a form of dog-fooding). If someone wants to know why they should be using your language, or proof that your language actually works, you can point out the fact that the compiler is written in your language.
* Compiler developers and bug reporters only need to know the language being compiled.
    * In addition, people who are really passionate about the language and who want to make extensions to it already have the tools to do so because the compiler is written in that language. They can just go and do it.
* If the language you're writing is a higher-level language than whatever you used to compile the original compiler, it might be easier and/or nicer to work in.
* It represents some sort of consistency check as the compiler should be able to compile itself into its own object code.  

Examples
* The first Scala compiler was written in Pizza (an experimental language by Martin Odersky). For version 2.0, the compiler was completely re-written in Scala.
* The first LISP compiler was incrementally written and tested using the pre-existing LISP interpreter until the creators were confident that it could compile itself.
* Haskell, C, C++, Python, and Rust are all bootstrapped, to name a few. There is a more comprehensive list on Wikipedia: [List of Bootstrapped Compilers](https://en.wikipedia.org/wiki/Bootstrapping_(compilers)#List_of_languages_having_self-hosting_compilers)  

Jake's Exercise:  
[T-Diagram Reading](Files/T-Diagrams.pdf)  
[T-Diagram Exercise](Files/BootstrapExercise.docx)  
[T-Diagram Solutions](Files/BootstrapSolutions.docx)