# Domain Specific Languages

## Elixir

We discussed Elixir which is a functional programming language with a "ruby like" syntax that runs on the erlang virtual machine. We said that a DSL for erlang would allow you to define actors who receive messages by the endpoints to which they are attached and define functions for how they respond.

We also discussed the question of deciding to build a language or a library.

### Reasons to build a language:

- If you aren't targeting programmers/engineers
- If you want a specific/new syntax
- For prestige
- For very bounded problems

### Reasons to build a library:

- Input and output (from your system) are more easily generated/handled programmatically
- Libraries are easier for other programmers/engineers to use and edit