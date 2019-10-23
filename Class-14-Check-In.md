# Check In
- Rules of do and the `<-` (>>=)
  - how does it decide which bind to use ~ and what "m" to wrap a value in
- How template haskell is wonk (jank) 
  - documentation is bad :( 
  - use of [| |] at top level declarations
    - don't need $ for top level declaration splices
    - [| |] :: Q Exp
       - also [e| |]
    - [d| |] :: Q [Dec]
    - [p| |] :: Q Pat
    - [t| |] :: Q Type
  - Lift Typeclass
    - instances for things we'd think would be nice (th-orphans)
      - Name, Exp, Dec
    - [| e |]
      - e :: (Lift t) => t
  - more examples that cover
    - canonical use cases of QuasiQuoter and TemplateHaskell
    - can I use haskell I parse in my QuasiQuoter
      - haskell-src-ext and parsec have parsers for you to use
    - Representing computation as an AST as an algebraic data type
    - generate runtime code example
    - interactive code example
  - Compile time vs RunTime
    - when the metaprogramming comes in
      - when do we need to generate code
      - why can't I (when can I) Lift (IO ())
    - ic08 in Exemplars
  - Categorizing activity (Lab) to apply between examples and projects
  - How does the user interact with these programs
- special topic: repling a eDSL

# Small Group Notes

## Harrison, Nate, Chris

- Regardless of domain, it's really challenging to come up with representations that are appropriate and subsequently canonicalize / normalize if appropriate.
- Template Haskell is a _mess_ (`[| WONK |]`):
  - Documentation is really lacking and it's difficult to find answers to 'weird' questions
  - Quasiquoting to produce top-level declarations is really strange
  - The `Q` monad supports a certain level of state management, but it's strange and poorly documented

## Jinqi, Patrick, and Maddie Discussion:

#### Do notation 
- Name -> Action
- Actions have side effects
- Pure = not wrapped in a monad/no side effects 
- What's the difference between do notation and =>> (besides syntax)?

#### Learning from classmates' experiences:

- Can analyze input at compile time to take advantage of TH
- `lift` is used to go from Haskell to TH expression language
