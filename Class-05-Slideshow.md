# Slideshow

## Errata

## Group Discussion Questions

### What are the advantages / disadvantages of making operations on `pict`s functional?

#### Advantages

- Can use one `pict` and implement step-wise slide refinement
- No weird stateful side-effects where modifying one slide modifies others
- This is a declarative problem, and functional languages are good at expressing declarative ideas

#### Disadvantages

- Difficult to track information that is "usefully" mutable; e.g. cannot just say "slap on the current slide number"

### What problem was `launder` introduced to solve? Advantages / disadvantages of this representation? Other solutions?

#### Problem

- Sometimes it is ambiguous what `pict` to identify with `find-` (e.g. for drop shadows); `launder 

#### Advantages

#### Disadvantages

#### Other solutions

### Why do the designers provide both drawing contexts and the `pict` abstraction?

### Why would the designers want to migrate to a small set of primitives?

### What does it mean that the designers made `slide` imperative? Advantages / disadvantages?

### Advantages / disadvantages of rendering slides during presentations instead of in advance?