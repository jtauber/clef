---
tags: [clause, subordination, biber-1988]
unit: clause
---
# Past participle clauses

Detached clauses headed directly by a past participle and functioning adverbially, as in *built beside the river, the mill flooded every winter*.

## Conventions

- Count each detached adverbial clause once and mark its head past participle.
- Include initial, medial and final clauses, but exclude clauses whose first verb is a present participle such as BEING or HAVING.
- Exclude finite past tense, passive and perfect verb phrases, attributive adjectives and reduced relatives modifying a noun.
- A participle with its own expressed subject can still head a detached adverbial clause.

## Notes

Feature 26 in section H2 of [@biber_1988, p. 233].

Biber's VBN category includes past-tense forms, making hand checking essential. The manual `biber` rule preserves this requirement; `biber-candidates` exposes the printed pattern before that checking. The feature definition includes genuine clauses that fall outside the limited automatic context.

MAT 1.3.2 assigns PASTP automatically to VBN after punctuation and before PIN or RB. An input VBD does not qualify. [@mat]

MFTE 1.6.0.2 reports `VBNCls` with constituency tagging enabled. It follows first-child links from the root of the Stanza tree through S, S and VP to VBN. This selects *built* in *built in a month, the cabin survived a century*. The absolute clause in *the task completed, we went home* falls outside that pattern. The word must still carry VBN when the constituency pass runs. MFTE tests the tag at the first matching copy of the whole sentence in the document. An earlier copy can receive or block the tag. CLEF follows that lookup. [@mfte]

Pybiber 0.3.1 counts a VBN tagged `advcl` or `ccomp` at document start or immediately after a token labelled `punct`. In *built in a month, the cabin survived a century*, BUILT qualifies at document start. The same test can count a quoted complement, as in *we heard him say, “Finished at last.”* [@pybiber]

The contextual rules distinguish an adverbial attachment from modification of a noun or pronoun. In a chain beginning with BEING or HAVING the first verb identifies the clause. A comma by itself does not resolve a detached modifier’s function.

An initial noun phrase and participle can introduce an absolute construction. In *the task completed, we went home*, the second subject WE helps distinguish the absolute from a modifier of TASK.
