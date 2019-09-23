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

- Sometimes it is ambiguous what `pict` to identify with `find-` (e.g. for drop shadows); `launder` makes particular visible things un-`find-`-able

#### Advantages

- Very easy to understand operation

#### Disadvantages

- Limiting when you need access to all instances of an ambiguous match

#### Other solutions

### Why do the designers provide both drawing contexts and the `pict` abstraction?

- Like Template Haskell, the designers provide both a very low-level set of primitives for flexibility and a high-level abstraction (i.e. `pict`) over that low-level system with commonly useful conveniences

### Why would the designers want to migrate to a small set of primitives?

- A small set of primitives is easier to maintain, and reduces the cognitive overhead of the users. The most important thing is that the available primitives cover the determined problem space

### What does it mean that the designers made `slide` imperative? Advantages / disadvantages?

#### What does it mean

- Slides can be created "on-the-fly"

#### Advantages

- Can't reuse slides (in the sense of making presentations not repetitive; sort of a meta-advantage)

#### Disadvantages

- Can't reuse slides :)

### Advantages / disadvantages of rendering slides during presentations instead of in advance?

#### Advantages

- Cross-platform support (i.e. presentation context support)

#### Disadvantages

- Rendering slides might not terminate, presentation takes literally infinite time