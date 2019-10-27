# Design Questions, Categorized

## Implementation Concerns

### Features and Functionality

- What existing functionality or infrastructure do I want to reuse?
  - What tools could my language extend?
- What _results_ do I want to produce?
  - Outputs:
    - Generate another program?
    - Provide an interactive prompt?
    - Generate some other artifact?
  - Behaviors:
    - Modifying some program (as) input
    - Modifying the world (e.g. the execution environment)
    - Modifying the programmer
- How can I simplify the number of features?
- How can my language be extended?
  - (How) can primitives in the language be composed?
  - Can users write libraries in my language?
    - Code Reuse, Generally:
      - Modules, typeclasses, polymorphism
      - Does the object or host language provide a/the code reuse model?
  - How can users use libraries in my language?
    - Linking for additional runtime behaviors?
    - Interaction with the filesystem and execution environment
    - Reuse of the host language import model vs. defining your own import model

### Domain-Specific Considerations

- What optimizations can I do for the domain of my language?
  - Workflow optimization (e.g. tooling)
  - Code / runtime optimization (e.g. performance optimizations coming from domain knowledge)

## User Concerns

### User Identity

- Who are my users?
  - How many types of user?
  - What is each type of user bringing in?
  - What does each type of user need?
  - What is each type of user expecting?
  - What is the technical skill level of each of the user types?
    - What level of familiarity with the host language?
  - Are the types available appropriate for the domain?
  - How are the types of users similar/dissimilar?
  - How do the types of users interact with each other, and should the language reflect that?

### User Ability

- Why are my users using my language?
  - What is the state-of-the-art (common practice in the domain)?
    - How can users reuse with minimal effort their existing workflow (tools + knowledge) to use my language?
  - What is not available to users in the domain currently?
  - What are some representative use cases?
  - How much time, frustration, and effort can I save my users?
- What are my users able to do?
  - What are the primitives and initial basis of my language?
  - What are my users _not_ able to do?
    - Should my language be Turing-complete?
    - What features of a general purpose language do users not need to use in the domain?
  - Iterative development:
    - What happens when the user changes a program?
