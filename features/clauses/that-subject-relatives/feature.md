---
tags: [clause, subordination, biber-1988]
unit: clause
---
# THAT relatives on subject position

Relative clauses introduced by THAT in which the relativized position is the subject, as in *the dog that bit me*.

## Conventions

- Count each relative clause once and mark THAT only.
- Include restrictive relatives with nominal antecedents and an overt THAT.
- Exclude object relatives, content clauses complementing verbs, adjectives or nouns, and demonstrative THAT.
- An adverb between THAT and the relative-clause verb does not change the subject relation.

## Notes

Feature 29 in section H3 of [@biber_1988, p. 234].

Biber tests N + THAT + optional ADV + AUX/V, with hand identification across tone-unit boundaries. The rule implements the contiguous automatic case using Penn tags and the printed auxiliary forms. It does not infer a subject dependency.

MAT 1.3.2 allows up to two intervening adverbs or negators before the verbal cue. In *the man that is waiting*, the later demonstrative pass replaces the subject-relative tag on THAT. [@mat]

Pybiber 0.3.1 counts THAT after a Penn tag beginning with `N` or `CD` or containing `DT` if the dependency label on THAT contains `nsubj` [@pybiber]. In *the dog that barked and that chased us*, spaCy labels both occurrences of THAT as subjects. Only the first counts because the second follows AND.

Unsupported for MFTE 1.6.0.2. THRC combines THAT relatives in subject and object position. Neither its basic columns nor its extended stance categories give a separate count for this feature. [@mfte]

The contextual rules check the role of THAT inside a relative clause attached to a noun or pronoun. A dependency analysis that treats a noun complement as a relative can still produce a false positive.
