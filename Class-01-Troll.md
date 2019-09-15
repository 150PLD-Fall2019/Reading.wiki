# Troll Class Discussion

## Errata

Running list of typos / issues found in the paper: 

- Section 2, "The Basics of Troll": "When you roll several dice at the same **dice**..."
- Section 3, "Differences From Roll": Fourth bullet point conflates `< 3 x` with `3 > x`, where it should absolutely be `3 < x`.

## Small Group Discussion Summary

### Q1: To what extent is Troll a DSL? What are advantages/disadvantages to Troll being a DSL?

Troll is a domain-specific language.

#### Advantages:

- Terse notation
- Less boilerplate than loading a package in an existing language; constraints can be freeing
- Independent concrete syntax - in contrast, a library, package, or plugin, which uses some language's concrete syntax, needs to handle and support versioning of that language (i.e. Python 2.x vs Python 3.x)
- Abstracts unnecessary information away from user (limited scope)
- Better able to specify its domain
- Don't need previous knowledge of another context (i.e. another language)

#### Disadvantages:

- Inflexible
- Integrates poorly into other languages
- Hard to learn; unfamiliar syntax for anything complex
- Limited applicability and perhaps also adoption (limited scope)
- Cost of design, implementation, and maintenance
- A library added on to an existing language would be simpler for programmers who already knew that language to learn and have access to

### Q2: Would you want to be able to interoperate Troll with arbitrary general-purpose languge expressions? What would those expressions look like? How would the implementation change if you did? 

- Could feed a string into a Troll function call, where the string is the entire troll program
- Could have a Troll interpreter object where you would be able to write things such as repeat constructs in the general-purpose language, and then simply call the Troll functions from within that
    - But how do we perform the probability calculations if we're not using Troll functions to do the repetition?
    - Could build up a Troll data type with each roll made, and call something like Troll.eval() with your data type whenever you want to evaluate the probability
- Some way to encode a larger/full game.

### Q3: Explain how Troll compiles repeat loops. Under what circumstances does Troll report a non-termination error?

### Q4: Why are local bindings so costly? Might there be further optimizations that could be used?

- Local bindings are slow because the normalized probability distribution of the variable assigned to must be calculated first, so some optimizations are lost. However, we were not sure if some local bindings could be (or are) optimized. e.g. `x := d6; x + x` is equivalent to `2*d6` (we think); is the first one slower, and does it have to be?

- Local bindings might be slow because instantiated values persist forever. 
- Optimizations:
  * If true, one optimization might be to do a liveness analysis on variables, to see when they can be safely overwritten. 
  * Another unrelated optimization would be to try to make what's going on in the let substitution more explicit:
  * For the above, Jack suggested, "In a world where x := 6,______________", which is explicit about what's going on - especially if you use the movie-guy voice.
The interpreter which calculates probability distributions must calculate all possible outcomes. Since the two `x`s after the semicolon in the expression must be the same dice roll. In order to calculate the expression for `x + x` we must construct the finite map. This makes the expression expensive.

### Q5: What would Troll-specific tool support look like? How would Troll users benefit from such tooling?
- Graphical interpretation, i.e. Juypyter notebook kernel?
