# Case Study
## DeckBuild


Our group's notes/what we did in class (Charlie, Chris, Patrick):
- We have added a new liftCtype on line 66:
`liftCtype DISCARDS = return $ ConE (mkName “DISCARDS”)`
- To parser.hs, we add a line for the discard type on line 107:
`“discards” -> DISCARDS`
- We discussed having negative cards, but we see that that may be tricky
