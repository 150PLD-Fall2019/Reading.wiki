# Hakaru
## Evaluation (Mert, Patrick, Maddie, JM)
### Software Ecosystem 
- We didn't feel like we could properly evaluate this for Hakaru given what was in the paper. 
- Because Hakaru is embedded within Haskell, it can be integrated into larger Haskell programs.
### Software engineering
- Documentation is well done
- Uses Template Haskell
- Code in the paper is at times unexplained, particularly the disintegrated code
- __Weak Accept__ 
### Abstract Syntax and Internal Representations
- Representation and syntax is appropriate for the domain
- It allows for domain specific optimizations
- Mentions HOAS
- __Strong Accept__ 
### Related Work and Background
- Discusses why Hakaru is not a shallow embedding like other DSLs in the domain such as Venture and Anglican
- __Strong Accept__ 
### Clarity
- The meaning of certain terms, such as disintegrate, in the paper was left somewhat unclear to us
- __Weak Accept__ 
### Documentation
- Well-formated website provides example workflows and helpful explanations
- __Strong Accept__ 
### Concrete Syntax 
- We are convinced that certain expert in the domain could easily understand the language
- We thought ability to compose models would be very helpfult to users
- We are concerned that somewhat unfamiliar with functional programming and programming languages would struggle to understand the concrete syntax
- __Weak Accept__ 
### Evaluation 
- Future work, such as better support for high dimensional arrays and trees, is well-explained.
- We thought that the paper was lacking in terms of a formal evaluation and explanation of the process they used to reach such an evaluation. 
- __Strong Accept__

## Evaluation (Jared, Elif, Matthew, Dana)
### Software ecosystem: AT LEAST WEAK ACCEPT
    - At least weak accept
    - We don’t entirely agree with Software Ecosystem Rubric : Maybe instead for Software Ecosystem maybe Weak Accept is sufficient for strong accept as well 
### Software Engineering (Functional Programming) : STRONG ACCEPT
    - Radiant: used Maple, code examples are explained well for those with prior Probabilistic Programming experience, which was likely their target audience 
### Abstract syntax and internal representations : STRONG ACCEPT
    - Domain-specific optimizations
    - Ease of composability 
### Related Work and Background : STRONG ACCEPT
    - Good references of related work 
    - Jared knows a lot of the papers and feels they are relevant to what the paper is going for
### Clarity - WEAK/STRONG ACCEPT
    - Some terms are not well defined: why is it so hard to find what a `measure` is
    - Depends on who is reading it - those with probabilistic programming experience may rate this differently 
### Documentation and Usability - STRONG ACCEPT
    - Documentation site is very thorough and useful
    - Paper includes comprehensive code examples that are useful
### Code generation, Compilation, and Metaprogramming : STRONG ACCEPT
    - codeGen heavily simplifies artifact generation
    - They create the code that generates conditional distributions
    - Conditional distributions: Fn from Observation -> what is being inferred
### Concrete Syntax and User Interface (Language FrontEnd Design) : STRONG ACCEPT
    - It’s Haskell
    - You don’t need to know Maple
    - Use Kinds as a way to make two different namespaces
### Evaluation (Composing Feedback and Evaluation) : REJECT
    -  Reject - no evaluation of the language is present
### Discussion and Future Work (Metacognition) : STRONG ACCEPT
    - Strong Accept - future work is mentioned in the conclusion



