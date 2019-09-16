# Domain Specific Languages

## Elixir

We discussed Elixir which is a functional programming language with a "ruby like" syntax that runs on the erlang virtual machine. We said that a DSL for erlang would allow you to define actors who receive messages by the endpoints to which they are attached and define functions for how they respond.

We also discussed the question of deciding to build a language or a library.

### Reasons to build a language:

- If you aren't targeting programmers/engineers
- If you want a specific/new syntax
- For prestige
- For very bounded problems

### Reasons to build a library:

- Input and output (from your system) are more easily generated/handled programmatically
- Libraries are easier for other programmers/engineers to use and edit

---------------------
- Scribe: JM 
- Manager: Jake
- Ambassador: Jack

## Ocaml
### About Ocaml
- General Purpose Language that is related to ML 
- Designed to be academic language which can evolve quickly
- It adopts the functional programming features of ML, and adds type safe object oriented programming features.
   - We aren't familiar with anyone who uses the OO part of Ocaml

###  How a DSL might capture the essence of Ocaml
#### Expected Features:
- Creating data types with value constructors
- Pattern matching
- Extendable

These sorts of features might be useful for a DSL whose domain is open-ended (for instance, a game building language). However, these features are pretty general, and we had a hard time thinking about how they might appear in a DSL.

### Superfluous Features
- Object Oriented Programming

## Checklist for DSL designers
- [ ] Who is the audience? 
  - What do they already use? 

- [ ] Use case
  - Would your audience use language you are designing? 

- [ ] Scope
  - Before adding something: does it complicate what the language already does?
  - Number of features: Can you do all the features you are proposing very well? Or, will quality of each feature be compromised? 

## Language vs Library
There are cases where this may not always be clear.

One reason to favor libraries would be the case where a language already offers some of the features that you would like to implement. Also, if the audience is already familiar with a language, simply adding a library might make it easier for them to use your tool.

---------------------
- Scribe: Remmy
- Manager: Jacyln
- Ambassador: Mert

## Javascript

We discussed about what the essence of Javascript was, which we proposed to be anything Web-related. Our identification with regards to the usage of Javascript encompasses front end and back end purposes, as opposed to solely the front end, which Javascript is known better for. With the essence of Javascript in mind, we discussed about what was necessary and expected in Javascript, which we proposed to be any properties or operations that are DOM-related. We also discussed about what was extra in Javascript, including the optional semicolon. It was a little hard for us to come up with extraneous features of Javascript, because different aspects of Javascript had specific use cases and clients. We talked about input validation in the front end versus the back end, where the front end validation may be circumvented so it is better for validation to take place in the back end, but Javascript is now also used for the back end so this case doesn't work. Our discussion ended here.

---------------------
- Scribe: Long
- Manager: Yash
- Ambassador: Jingqi

## Python

We discussed Python, which is a general purpose language known for being very easy to pick up. When we were discussing the essence of Python, it is hard to come up with anything beyond its primitive types, the interactive shell, and basic functions on types. Since Python has such a large standard library, it is hard to get to the essence of it. However, we all agree that the general selling point of Python is its very intuitive syntax, so perhaps the large standard library is necessary to support this.

### Superfluous Features
- a lot of things since Python has an enormous standard library

## Checklist for DSL designers
- [ ] What are we trying to accomplish with this DSL?
- [ ] What are the key things we need to do to accomplish our objective (ie memory management, abstractions)?
- [ ] What do we want this language to offer that others don't?
- [ ] What important optimizations can we make (ie approximation of dice-rolling probability space)?
- [ ] Which general purpose language should we use to build this DSL (based on use case)?

## Ti<i>k</i>Z ist _kein_ Zeichenprogramm

Ti<i>k</i>Z is a domain-specific language embedded as a library within another domain-specific language, LaTeX. LaTeX is used for typesetting papers, and Ti<i>k</i>Z is used for generating vector images within LaTeX documents. By being an embedded library instead of a standalone product, Ti<i>k</i>Z is able to use constructs already present in LaTeX, such as lists, loops, and numerical calculations. Also, when mathematical expressions are used within diagrams, Ti<i>k</i>Z gets to pass all of that formatting up to LaTeX to deal with.

### Languages vs Libraries

In the case of Ti<i>k</i>Z, the author chose "both" as the answer to this question, which shows that it's not always clear when one should be used instead of the other. Libraries are great when a language is missing functionality that makes sense for it to have; lots of mathematical and scientific papers need diagrams, and existing ways of doing this required using an external tool to render an image and then importing that image. Libraries are also good when they prevent a lot of "reinventing the wheel". Independent languages are good if the intended use-case is interacting mostly/entirely within the REPL. Languages are also useful when there is a need to output an artifact, such as a binary executable. Ti<i>k</i>Z produces artifacts in the form of vector images, but specifically vector images that LaTeX can read.

---------------------
- Scribe: Pi
- Manager: N/A
- Ambassador: [I'm bad with names, and I only wrote down their name on the paper I turned in. Oops.]


## Cmake

We discussed Cmake, a DSL / Tool for building complex systems across multiple environments. For example: if you had a product which needed to be compiled on different hardware, using different compilation mechanisms, Cmake allows that to be abstracted away from the platform compilation specifics. 

It is a DSL and likely wouldn't make sense as a library per say. However, it's obscure and has a learning curve. A Meta-language for making make (or similar) files is a good high-level description of Cmake. The use case is limited to people who have the exact need for something that Cmake does.   


---------------------
- Scrrrribidy-scribe: Jared
- Ambassador: Skye S 
- Manager: Maddie
