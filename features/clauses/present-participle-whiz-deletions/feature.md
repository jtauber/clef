---
tags: [clause, subordination, biber-1988]
unit: clause
---
# Present participle WHIZ deletion relatives

Reduced relative clauses headed by a present participle and modifying a preceding noun, as in *the person carrying the lantern*. WHIZ deletion refers to a relative clause expressed without a WH relative word and a form of BE.

## Conventions

- Count each reduced relative clause once and mark its first present participle.
- Include BEING-led passive modifiers, marking BEING rather than the following past participle.
- Exclude finite progressives, full relative clauses, detached adverbial clauses, nominal gerunds and attributive modifiers before a noun.
- A clause modifying a nominal remains a reduced relative when separated from it by punctuation.

## Notes

Feature 28 in section H2 of [@biber_1988, p. 233].

Biber first tests N + VBG and then edits the function by hand. The manual `biber` rule represents the edited result; `biber-candidates` is the unedited test. It cannot determine by itself whether the participle modifies the preceding noun.

MAT 1.3.2 assigns WZPRES automatically to VBG immediately after an N-prefixed tag. It has no following-word test or quantifier-pronoun alternative. [@mat]

MFTE 1.6.0.2 reports `VBGRel` with constituency tagging enabled. It looks for a noun phrase whose first two children are NP and VP, in that order. The VP must begin with VBG, and the word must still carry VBG when the constituency pass runs. This selects *carrying* in *the person carrying a lantern led the way*. A comma between those two constituent children breaks the pattern. MFTE tests the tag at the first matching copy of the VP in the document. An earlier copy can receive or block the tag. CLEF follows that lookup. [@mfte]

Pybiber 0.3.1 counts a VBG labelled `acl` immediately after a token with UPOS `NOUN`. In *the students working upstairs*, WORKING qualifies. In *the students, working upstairs, did not hear the bell*, the comma breaks adjacency even when WORKING modifies *students*. [@pybiber]

The contextual rules distinguish an adverbial attachment from modification of a noun or pronoun. In a chain beginning with BEING or HAVING the first verb identifies the clause. A comma by itself does not resolve a detached modifier’s function.
