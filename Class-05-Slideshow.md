# Slideshow
## Group Discussion Questions

### What are the advantages / disadvantages of making operations on `pict`s functional?

#### Advantages

- Can use one `pict` and implement step-wise slide refinement
- No weird stateful side-effects where modifying one slide modifies others
- This is a declarative problem, and functional languages are good at expressing declarative ideas
- Functional languages make the creation and reuse of data structures very easy
- Allows composition of different functions we want to apply to a `pict` (ie different styling, positioning)
- Consistent with host language

#### Disadvantages

- Difficult to track information that is "usefully" mutable; e.g. cannot just say "slap on the current slide number"
- Hard to get information about the data structure, since it's stateless
- No inheretence

### What problem was `launder` introduced to solve? Advantages / disadvantages of this representation? Other solutions?

#### Problem

- Sometimes it is ambiguous what `pict` to identify with `find-` (e.g. for drop shadows); `launder` makes particular visible things un-`find-`-able

#### Advantages

- Very easy to understand operation
- Solves the specific problem of making drop shadows

#### Disadvantages

- Limiting when you need access to all instances of an ambiguous match
- Launder may be a confusing term
- May be an "extra" or "unnecessary" feature

#### Other solutions

### Why do the designers provide both drawing contexts and the `pict` abstraction?

- Like Template Haskell, the designers provide both a very low-level set of primitives for flexibility and a high-level abstraction (i.e. `pict`) over that low-level system with commonly useful conveniences
- In case pict functionalities are not sufficient or if a user might want more direct access and control, the drawing context is also provided

### Why would the designers want to migrate to a small set of primitives?

- A small set of primitives is easier to maintain, and reduces the cognitive overhead of the users. The most important thing is that the available primitives cover the determined problem space.

- Instead of trying to guess what functionality a user might want, the designers could also just leave it up to the users to build what they want by providing a minimal set of tools.

- You can implement them in multiple languages

### What does it mean that the designers made `slide` imperative? Advantages / disadvantages?

#### What does it mean

- Slides can be created "on-the-fly"
- Slides are made imperative by writing slides as a sequence of interleaved definitions and expressions, so that the slides appear stateful

#### Advantages

- Can't reuse slides (in the sense of making presentations not repetitive; sort of a meta-advantage)
- Can run through slides as though statefully
- Can edit future slides mid-presentation

#### Disadvantages

- Can't reuse slides :)
- The code won't look so functional

### Advantages / disadvantages of rendering slides during presentations instead of in advance?

#### Advantages

- Cross-platform support (i.e. presentation context support)
- Can know screen details (i.e. resolution, which is useful to match display's pixels instead of units in virtual 1026x768 space)
- Can make runtime edits to slides

#### Disadvantages

- Rendering slides might not terminate, presentation takes literally infinite time
- Rendering time for complex slides
- Must go through slides sequentially to view slide (i.e. can't choose which slide to start on)
- Pre-rendered slides (i.e. pictures) may not support animations
- "Everything could go wrong" at runtime based on bad runtime configuration
- We don't know what slides will look like until it's rendered