This chapter is primarily meant for people who want to expand the functionality of PKevo for their own needs. If you're interested in further developing the source code for PKevo, see [Chapter 6 - Maintaining PKevo](https://github.com/p4tTt1/pkevo/wiki/08:-Maintaining-PKevo).

## TL;DR
This is not a page, you just want to skim over. If you're serious about extending PKevo, take the time to read through this instead of rushing head over heels into the code. You have been warned!

## Philosophical Deep-dive
As already mentioned in the [Introduction Chapter](https://github.com/p4tTt1/pkevo/wiki/01:-Introduction), it was important for me to design the application in such a way that it would be possible for other researchers, to improve and adapt the functionalities without having to completely dissect the existing code. I also tried to keep the required programming and chemical skills as accessible as possible.

A modular application design combined with a clear structure and hierarchy were a must for this purpose. However, I also needed to assure that enough examples are already provided (either as fully implemented functions, clearly described templates or generous inline comments). The mechanisms for extending functionality are designed to be consistent whenever possible.

## What can be extended?
Generally, this can be split into 2 areas. On the one hand, you can extend the [functionality of the GE algorithm](https://github.com/p4tTt1/pkevo/wiki/06:-Extending-GE) by implementing new:
- Grammar Rules
- Fitness Functions
- Selection Strategies
- Replacement Strategies
- Crossover Operators

On the other side, you can also extend the [involved chemistry](https://github.com/p4tTt1/pkevo/wiki/07:-Extending-Chemistry) by adding new:
- Molecules (for starting and extending polyketides)
- Chemical Reactions (for building polyketides)
- (Sub-)strategies (mapping molecules and reactions with grammar rules)
