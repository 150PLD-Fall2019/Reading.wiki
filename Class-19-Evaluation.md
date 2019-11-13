# Evaluation

## Abstract Syntax and Internal Representations	
### Reject
- No abstract syntax/insignificant amounts of syntax
- Internal representations are needlessly complex, doesn't maintain the invariants it claims to maintain
### Conditional Accept
- Abstract syntax is present but lacking an important component for an important use case
### Weak Accept
- Foundation is good but there are unnecessarily complex features
### Strong Accept
- Representation is appropriately tailored to the domain

## Usability and Documentation
### Reject 
- Not present
### Conditional Accept
- Unintelligible documnentation
### Weak Accept
- Language features are explained but the explanation is complicated and difficult to understand
- Tutorial is present but the language features/implementation is not explained 
### Strong Accept 
- Explanation of language features and how to use is thorough and understandable 

## Concrete Syntax and User Interface (Language FrontEnd Design)	
### Reject
- Not Present
### Conditional Accept
- Concrete syntax does not encode the domain
### Weak Accept
- Syntax is potentially misleading, language ignores the bias of the users 
### Strong Accept
- Syntax is intuitive and useful for the domain

## Evaluation (Composing Feedback and Evaluation)
### Ways to evaluate
1. Performance
2. Usability
3. Portability
### Reject
- Self-evaluation not present
### Conditional Accept
- Evaluates in a non-useful way, e.g. doesn't compare to current standard for this domain
- Only evaluates with one pieces
### Weak Accept
- Evaluates with 2 relevant criteria, potentially more non-useful criteria
### Strong Accept
- Evaluates with 3 or more relevant criteria

## Code Generation, Compilation and MetaProgramming
### Reject
 - No Codegen
 - No Metaprogramming        
### Conditional Accept
- Codegen is not necessary or is not adapted from user input. Usage of metaprogramming seems cursory or unmotivated.       

### Weakly Accept
- Metaprogamming does simplify user experience in some way but implementer has not explicitly explained why it is useful (Slideshow).  

### Strongly Accept
- Usage of metaprogramming heavily simplifies artifact generation. 
- Clear understanding of how code would like without metaprogramming and why metaprogramming simplifies user experience (OptiML, Frenetic).