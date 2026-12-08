---
tags: [clause, subordination, biber-1988]
unit: clause
---
# THAT adjective complements

Finite content clauses introduced by overt *that* and complementing an adjective, as in *certain that the door is locked*.

## Conventions

- Count each clause once and mark THAT only.
- Include complements of predicative and attributive adjectives, including coordinated clauses with separate complementizers.
- Exclude verb and noun complements, relative clauses, demonstratives and SO ... THAT result clauses.
- Complements without overt THAT do not count.

## Notes

Feature 22 in section H1 of [@biber_1988, p. 231].

Biber tests ADJ immediately before THAT, with an optional tone-unit boundary handled by hand. The automatic rule uses Penn adjective tags and omits the unavailable tone-unit editing. No adjective lexicon, dependency check or exclusion for SO ... THAT is added.

MAT 1.3.2 marks THAT after a surviving JJ or PRED tag, even without an ensuing clause. Its later demonstrative pass can replace THAC. [@mat]

Pybiber 0.3.1 counts lowercase *that* tagged SCONJ directly after an ADJ. This can include the result clause in *so tired that he fell asleep*. [@pybiber]

MFTE 1.6.0.2 reports `ThJSTNCall` in extended mode for THAT immediately after a listed stance adjective. *I am glad that you came* qualifies. *It is important that everyone attend* receives only the general THAT-clause count because IMPORTANT is absent from the adjective lists. [@mfte]
