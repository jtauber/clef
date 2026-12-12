---
tags: [clause, subordination, biber-1988]
unit: clause
---
# THAT relatives on object position

Relative clauses introduced by THAT in which the relativized position is an object of a verb or of a stranded preposition, as in *the book that I read* or *the person that I spoke to*.

## Conventions

- Count each relative clause once and mark THAT only.
- Include direct-object, indirect-object and stranded-preposition relatives with overt THAT.
- Exclude subject relatives, zero relatives without THAT, content clauses complementing nouns, verbs or adjectives, and demonstratives.
- Determine the relative relation from the whole clause, not merely from the word immediately after THAT.

## Notes

Feature 30 in section H3 of [@biber_1988, p. 234–235].

Biber explicitly notes that this detector does not distinguish noun complements from true relative clauses. That source over-count is retained. The human feature annotations do distinguish them. Spoken relatives across tone-unit boundaries required hand identification, which the automatic rule does not reproduce.

MAT 1.3.2 counts THAT before a restricted set of subject cues, including an N token followed by POS. Noun complements can also match. [@mat]

Pybiber 0.3.1 applies the same preceding-tag test as for THAT subject relatives and requires `dobj` in the dependency label on THAT [@pybiber]. In *the person that he spoke to*, spaCy labels THAT `pobj`. The object of the stranded preposition therefore goes uncounted.

Unsupported for MFTE 1.6.0.2. THRC combines THAT relatives in subject and object position. Neither its basic columns nor its extended stance categories give a separate count for this feature. [@mfte]

The contextual rules check the role of THAT inside a relative clause attached to a noun or pronoun. A dependency analysis that treats a noun complement as a relative can still produce a false positive.
