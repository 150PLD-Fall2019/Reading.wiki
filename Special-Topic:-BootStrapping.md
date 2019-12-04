Bootstrapping is when a the compiler for a programming language is written in
that programming language.  

Fucking How?
* There are a few ways this can be done
* A very common way is to write a compiler for a small subset of your language in another language. For instance, if we were writing a language called Snake, and we wanted to write a compiler for Snake in Snake, we might first write a compiler for a smaller subset of the language (we can call it Snek) in another language, like C. Now, we can write a compiler for Snek in Snek, compile it with our compiler written in C, and now we have the machine code of a Snek program that can compile other Snek programs (including itself). From there, we can add language features to Snek until we've fleshed it out to be Snake.
* Another way to do this is to write an interpreter for Snake in some other language. Then, write a compiler for Snake in Snake, run it on itself, and use the interpreter to run the version that is doing the compiling. Now you have machine code compiled from Snake that compiles Snake programs.
* A much more time-consuming and big-brain method is to write the compiler for Snake in Snake, and then hand-compile it to Assembly from Snake (most likely in a non-optimized way). Now you have a binary that will compile Snake programs. Compile your compiler with that machine code, and boom you got a compiler, baby.