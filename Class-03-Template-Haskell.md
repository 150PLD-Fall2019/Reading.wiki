# Template Haskell Class Discussion

## Errata

Running list of typos / errors found in the Template Haskell paper:

- Second column of page one, first bullet point under the heading regarding the synthesis of previous work: "The representation of code by an ordinary algebraic datatype makes it possible **to** use Haskell’s existing mechanisms..." (the 'to' is missing in the paper)
- Second column of page six, directly below the `cross2e` example: "This **usees** the quasi-quote notation for patterns..." (misspelling of 'uses')


# Small Group Discussion

## Advantages/Disadvantages of same language for compile time and run time

### Advantages: 
- Language is easy to pick up


### Disadvantages: 
- Blurs line between meta-programming/programming
- Reuses syntax (i.e. $)

## Three layers of Template Haskell/Relations between them
- Compiling - State of normal compilation
- Bracket - State of compiling code within bracket quotes
- Splicing - State entered when encountering escape within quasi-quotes

### Advantages/Disadvantages of using each layer