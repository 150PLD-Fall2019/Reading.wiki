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
