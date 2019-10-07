# PADS
### Lingering understanding Questions
- What is Canonical representation?

### Design Questions
- How did dependent types come up for PADS? Why do you need them?

Type dependence is at the PADS level, not the host language level. In order to know what type is being used (say you have a data structure Teacher_T or Student_T) you need to know what data type you are about to parse.

- What was the process like for retroactively developing a formal calculus? How does the calculus cross over between languages?

- How are errors defined? Is it user-defined or PADS-defined?

It is defined by PADS but users can add error cases by making constrained types and data predicates. 

- Can you extend PADS - say you want a parser for Windows vs Unix (ie a parser with arguments or ability to gain metadata about a file/ configuration struct)

- Why embed PADS in host languages rather than have it be in separate file to be fed into different compilers?

There was a debate about this, a good idea but more an engineering question as opposed a science question. 

- what does the acronym PADS stand for? 

processing AD HOC data streams/sources
---
- why is this not a library? and not an extension to pandas?

- how do you design fault tolerance for domain specific languages?

- coming up with a grammar? concrete syntax first? or abstract syntax first? 

- how do you create a comprehensive test suite? do you create tests first
---