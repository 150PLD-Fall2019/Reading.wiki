# Feedback and reviewing (SCROLL DOWN FOR THE BIG DISCUSSION)

## Language 1

### Review 1

#### Instances of the Design Questions

- What results do I want to produce? - "... will be familiar to anyone who has implemented a memory manager."
- Who are my users? - "... and, as a bonus, might have seen how students struggle with {PROBLEMS THE DSL IS TRYING TO SOLVE}"
  - Also, first paragraph specifically states "anyone who has implemented a memory manager"
- Why are my users using my language?
  - Again, first paragraph of "implemented a memory manager"
- What are my users able to do?
  - Again, first paragraph of "implemented a memory manager"

#### Our Design Questions that are Missing

- How can I simplify the number of features?
- How can my language be extended?
- What optimizations can I do for domain in my language?
- What existing functionality or infrastructure do I want to reuse?
  - Not mentioned beyond name-dropping Immix.

None of these seem as if they would fit in these particular reviews; they're more focused on language extensibility while the review is focused on presentation of the ideas to the potential audience.

#### Design Questions We Don't Yet Have

 - Will my users be able to read my documentation? Who will read my paper?

#### Where There Weren't Design Questions

The second half was only about the paper itself, not the design.

### Review 2

#### Instances of the Design Questions

- What are my users able to do? - "I am not really sure what a {PROGRAM IN THE DSL} can be used for?"
- What results do I want to produce
  - second paragraph expresses uncertainty about the purpose.
- How can I simplify the number of features?
  - Second review mentions "when talking about how memory is laid out I would
    often describe how the various bits and bytes are laid out."
- How can my language be extended?
  - Second review mentions "it would be much easier to motivate the choices for
    the description if there was a simple tool that used it, or if there was a
    way for developers [etc...]"

#### Our Design Questions that are Missing

- What existing functionality or infrastructure do I want to reuse?
- What optimizations can I do for domain in my language?

None of these seem as if they would fit in these particular reviews; they're more focused on language extensibility while the review is focused on presentation of the ideas to the potential audience.

#### Design Questions We Don't Yet Have

#### Where There Weren't Design Questions

- "The authors have a tendency to be overly dramatic." This is feedback on the technical writing itself, rather than the design of the language. However, it's still super useful because the technical writing is how the DSL is communicated to a wide audience.

## Language 2

### Review 1

#### Instances of the Design Questions

- What existing functionality or infrastructure do I want to reuse?
  - Review 1 mentions "database solution or an XML table"
- What results do I want to produce? - "... to perform extremely specific operations on directory information."
- Who are my users? - "The potential target audience for this is tiny."

#### Our Design Questions that are Missing

- What are my users able to do?
- How can I simplify the number of features?
- How can my language be extended?

#### Design Questions We Don't Yet Have

 - Implied question: "Why are you dumb and why did you make me read this?" This is not very helpful, and this review in general did not offer actionable advice.
   - Especially the condescension of the quoted "cute".
 - Is the domain an appropriate place to make a DSL?

#### Where There Weren't Design Questions

### Review 2

#### Instances of the Design Questions

- What results do I want to produce
  - Review 2 states "DSL for manipulating file stores" and "utility [...] is
    [...] immediately obvious."
* What are my users able to do?
  - The second review states "use cases essentially boil down to querying the
    file store for various pieces of information."
- How can my language be extended? - "A way to update file stores."

#### Our Design Questions that are Missing

#### Design Questions We Don't Yet Have

- Implied question: "Have you proven all the things?" This _is_ useful, because it can suggest actual actions the designer can take to improve their language.

#### Where There Weren't Design Questions

### Review 3

This review did not discuss design questions

#### Instances of the Design Questions

#### Our Design Questions that are Missing

#### Design Questions We Don't Yet Have

#### Where There Weren't Design Questions




Scribe Notes:

Matt Turner
Pi
Jared
Mert

Paper 1

Did not show concrete use cases. Reviewer one felt they needed a slower ramp up to allow potential users to understand how they would apply the language without understaning everything about it. 

Did not consider audience. Reviewer two identified that they didn’t feel the approach presented by the paper mapped onto how they thought about the problem. 

Paper 2

Taking the idea of types beyond a piece of memory and extending it to a filesystem. 

Reviewer one didn’t see that it was applicable to them. Felt that other DSLs (database and xml) could do what this system. 

We talked a lot about the purpose of reviews and what good feedback was. 

Charlie, JM, Maddie, Jaclyn
Abstract 1:
- abstract doesn’t mention who are the users, not clear who the users are
- reviewer 1: says paper needs to be more accessible to readers, comments on the content and format of the paper
- reviewer 2: doesn’t understand what DSL can be used for
- writing style criticism is not a design question

Abstract 2:
- reviewer 1: not a very constructive review, but claims that abstraction is wrong for the use case, tone of review is negative and distracting from the actual content
- reviewer 2: discussion on implementation and evaluation of implementation is missing, provides concrete example for improvement
- reviewer 3: “clean solution,”  DSL provides a good number of features, shows different features, do not make promises you can’t keep

Other Notes:
- questions about distinguishing the reader/reviewer vs the users
- 


big group discussion 
====================

******1st Paper Reviews (We did not get to cover the 2nd paper in class, though we did touch on language. ******
******Scroll 4 More!!!!!)******

### Content vs Medium
Feedback for the paper and feedback for the language are mixed together 
ex: 1st reviewer :
The author has missed the marked on how familiar the reader is 
ex: Instead of generalizing for algorithms authors focused on a specific one, which perhaps narrowed the focus? 

**Good practice to keep these separate in the reviews.  **

“The medium is the message” — Matt Ahrens

Thought: Criticisms on how the paper is written is “low hanging fruit” for the reviewers sometimes

### Question addressed : Who are my users, what are they able to do?
“Students struggle to implement this” implies writer is in academia — but who is the User? Is it someone in the industry? Is it another academic? A student? All of the above? etc
“The code shown [..] and the pain that goes with it will be familiar to anyone who has implemented a memory manager.” The users are likely people who manage memory? 

### Question addressed: What are my users able to do ? 
Reviewer2: “However I am not really sure what a program in {DSL} can be used” 

### Question: How to edit our criteria? 
* Which part is about the content of DSL and which part is 
the way I present it? 
* Important to distinguish both when asking for feedback and for giving feedback, Clarity!

* Petition to refine “Why are my users using lng” to 
“How much easier to use [as opposed to existing methods]”

* Concrete results? 
Minimum viable program? 
* “How does a user use this?” environmental set-up, reproducing the experience of programming in the language
* Even if  the reader / reviewer is a power user in the domain, they are still new to the DSL — 
	Does the author onboard us to their language well?

* What are the limitations of the design / language 

### About language
** If I give you 9 things, you’ll read the first one, do that, and very little chance you’ll continue — weighted feedback?
** Not all positive feedback is constructive and not all negative feedback is evil 
{Positive, Negative} X {Constructive, Vacuous}
	      

### Phrasing! 
“If I was a user I would expect this” —> neutral 


