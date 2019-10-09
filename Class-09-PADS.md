# PADS
### Lingering Understanding Questions
- What is Canonical representation?

### Design Questions
- How did dependent types come up for PADS? Why do you need them?

   > Type dependence is at the PADS level, not the host language level. In order to know what type is being used (say you have a data structure Teacher_T or Student_T) you need to know what data type you are about to parse.

- What was the process like for retroactively developing a formal calculus? How does the calculus cross over between languages?

- How are errors defined? Is it user-defined or PADS-defined?

   > It is defined by PADS but users can add error cases by making constrained types and data predicates. 

- Can you extend PADS - say you want a parser for Windows vs Unix (ie a parser with arguments or ability to gain metadata about a file/ configuration struct)

- Why embed PADS in host languages rather than have it be in separate file to be fed into different compilers?

   > There was a debate about this, a good idea but more an engineering question as opposed a science question. 

- What does the acronym PADS stand for? 

- What prompted the decision to make a top-down parser?

   > PADS lends itself to a top-down parser since parts of the data description may depend on what came before it.

- How would humans write data descriptions? We may not be able to write the entire description in one go since we don't fully know what is in the grammar.

   > Writing a good data description is an iterative process: we can trial and error and see what works and doesn't and iteratively improve on the description.

- How can we apply machine learning to infer the data description?

   > There wasn't a machine learning expert on the team, so this area can be further improved.

- Who is the intended user? (expert in domain or expert in writing parsers, eg)
- What do Parsers to better?

- processing AD HOC data streams/sources
  - why is this not a library? and not an extension to pandas?
  - how do you design fault tolerance for domain specific languages?
  - coming up with a grammar? concrete syntax first? or abstract syntax first? 
  - how do you create a comprehensive test suite? do you create tests first
  - How would the parser account for incorrectly/weirdly formatted data?

    > That was an important design decision we had because we did not want to assume that the data description the user would give us wasn’t a guarantee of the data set. When it detects an error, it marks the error and then keeps going (returns a metadata structure that describes the error). 


---

### Historical/contextual questions
- How did the hopes in the paper work out?
    - An extension of this question: “what went wrong? what went right?

      > Getting adoption [of the DSL/project] is tough; there were some people using it at AT&T, etc. If we had done it in Python that probably would have been more successful; there is a lot of work to do but that isn’t really work you get rewarded for, as a researcher. we didn’t (but wanted to) make the project more available, more accessible, easy to use. There are other tools which could make a more polished version that would transfer to use, so you could do it but  just didn’t. 

- Is PADS in use today?

   > It is in active use; Galois is using it, DARPA too.

