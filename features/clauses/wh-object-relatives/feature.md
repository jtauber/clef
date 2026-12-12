---
tags: [clause, subordination, biber-1988]
unit: clause
---
# WH relatives on object position

WH relative clauses with a relativized object position, including objects of stranded prepositions, as in *the gardener whom I met* or *the book which I referred to*.

## Conventions

- Count each clause once and mark its WH-word.
- Include restrictive and non-restrictive relatives with overt WHO, WHOM, WHOSE or WHICH; WHOSE can introduce an object noun phrase.
- Exclude subject relatives, embedded questions, fused relatives and sentence relatives.
- A preposition carried before the relative word belongs to pied-piping relatives instead; this category includes stranded prepositions.

## Notes

Feature 32 in section H3 of [@biber_1988, p. 235].

Biber's detector checks that the token after WHP is not an adverb, auxiliary or verb. It does not check for a later verb or an object gap. It shares the subject-relative rule's two-word prefix and narrowly positioned ASK/TELL exclusion.

MAT 1.3.2 tests for no following RB, XX0, MD, verbal tag or listed DO/HAVE/BE form. A form of ASK or TELL exactly three tokens before the WH-word blocks the tag. [@mat]

Pybiber 0.3.1 accepts a dependency label containing `obj` on the WH-word [@pybiber]. This includes `pobj` on WHICH in *the book which he referred to*. Only lowercase *who* can follow intervening punctuation, so pybiber misses WHOM in *the gardener, whom I met yesterday*.

Unsupported for MFTE 1.6.0.2. WHSC groups WH subordinate clauses without identifying the role or antecedent of the relative expression. Neither its basic columns nor its extended stance categories give a separate count for this feature. [@mfte]

The contextual rules use the relative predicate’s nominal antecedent and the role of the WH phrase. After ASK and an addressee, they prefer an embedded-question reading. A genuinely relative clause after ASK can have the same words.
