---
tags: [clause, subordination, biber-1988]
unit: clause
---
# THAT verb complements

Finite content clauses introduced by overt *that* and functioning as a verb's complement or as a clausal subject. They report the content of a statement, belief, perception or other proposition.

## Conventions

- Count each clause once and mark its complementizer THAT only.
- Include coordinated complements with their own THAT, clauses separated from the governing verb by an intervening phrase, and clausal subjects.
- Exclude adjective and noun complements, relative clauses, demonstrative THAT and result or purpose subordinators.
- An omitted complementizer does not supply an occurrence; Biber treats THAT deletion separately.

## Notes

Feature 21 in section H1 of [@biber_1988, p. 230].

The Biber rule reconstructs the three automatic alternatives (a)–(c). Its restricted verb lists, immediate context and noun-phrase approximations can miss genuine complements and count other uses. Alternative (d), the hand-checked spoken-text tone-unit branch, is not implemented because no tone-unit annotations are supplied. Sentence start is not silently added as an alternative to the printed ALL-P in (a).

MAT 1.3.2 assigns THVC to THAT in three token patterns. The prepositional pattern requires one to three intervening non-N tokens before the noun. A later relative or demonstrative assignment can replace THVC. [@mat]

Pybiber 0.3.1 counts lowercase *that* tagged SCONJ directly after a VERB. This includes *whispered that* and misses *explained to the visitors that*. [@pybiber]

MFTE 1.6.0.2 reports `ThVSTNCall` in extended mode for THAT immediately after a listed stance verb that retains a verb tag. In *she said that he had arrived*, THAT counts. In *she has said that she will return*, SAID receives the perfect tag `PEAS` and THAT falls outside this count. The basic `THSC` total also covers THAT after adjectives and other governors. [@mfte]
