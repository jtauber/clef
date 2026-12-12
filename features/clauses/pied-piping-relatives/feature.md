---
tags: [clause, subordination, biber-1988]
unit: clause
---
# Pied-piping relative clauses

Relative clauses in which a preposition precedes and travels with the WH relative phrase, as in *the colleague to whom I wrote*.

## Conventions

- Count each clause once and mark its WH relative word. The preposition is context.
- Include restrictive and non-restrictive relatives and larger phrases such as IN WHOSE HOUSE.
- Exclude direct or embedded questions, free relatives without a nominal antecedent and relative clauses with a stranded preposition.
- A multiword preposition still introduces one relative clause.

## Notes

Feature 33 in section H3 of [@biber_1988, p. 235].

Biber tests PREP + WHP without checking for a nominal antecedent or for relative rather than interrogative function. The rule preserves that simple test and uses the preposition list from no. 39.

MAT 1.3.2 requires PIN followed by a lowercase WH form. TO becomes PIN before these WH forms, so *to whom* qualifies even with an input TO tag. [@mat]

Pybiber 0.3.1 counts a W-tagged WHO, WHOM, WHOSE or WHICH after a token tagged `IN` [@pybiber]. In both *the colleague to whom I wrote* and *to whom did you write?*, spaCy tags TO as `IN`. Pybiber counts both the relative and the direct question. A `TO` tag would rule out the match.

Unsupported for MFTE 1.6.0.2. WHSC groups WH subordinate clauses without identifying the role or antecedent of the relative expression. Neither its basic columns nor its extended stance categories give a separate count for this feature. [@mfte]

The contextual rules look for a fronted preposition after an antecedent or coordination. They distinguish *the colleague to whom I wrote* from the stranded preposition in *the colleague whom I wrote to*.
