---
tags: [clause, subordination, biber-1988]
unit: clause
---
# Past participle WHIZ deletion relatives

Reduced relative clauses headed by a past participle and modifying a preceding noun or quantifier pronoun, as in *the report written by the committee*. WHIZ deletion refers to a relative clause expressed without a WH relative word and a form of BE.

## Conventions

- Count each reduced relative clause once and mark its first past participle.
- Include irregular participles and noun modifiers with or without an expressed agent.
- Exclude full relative clauses, finite past-tense clauses, detached adverbial clauses and ordinary attributive adjectives before a noun.
- BEING-led reduced relatives are present-participle WHIZ deletions, even when they have passive meaning.

## Notes

Feature 27 in section H2 of [@biber_1988, p. 233].

Biber requires hand editing, particularly to distinguish reduced relatives from finite past tense after a noun. The manual `biber` rule retains that requirement; `biber-candidates` is the unedited positional pattern. Its noun, quantifier and following-word restrictions remain visible.

MAT 1.3.2 assigns WZPAST automatically after an N-prefixed tag or one of its quantifier pronouns. VBN and an immediately following PIN, RB or listed BE form are required. [@mat]

MFTE 1.6.0.2 reports `VBNRel` with constituency tagging enabled. It looks for an NP followed by a VP as the first children of a noun phrase, optionally with one punctuation node between them. The VP may begin with VBN or with an adverb phrase followed by VBN. In the latter case MFTE tests the second word of the VP, so *recently approved* qualifies but *very recently approved* can be missed. With adjacent NP and VP, MFTE also tests the first participle of each of two coordinated VPs. The word it retags must still carry VBN. MFTE tests the tag at the first matching copy of the VP in the document. An earlier copy can receive or block the tag. CLEF follows that lookup. [@mfte]

Pybiber 0.3.1 counts a VBN labelled `acl` immediately after a token with UPOS `NOUN`. In *the people invited were waiting outside*, INVITED qualifies regardless of what follows it. In *anyone chosen for the team*, the preceding pronoun puts CHOSEN outside pybiber’s count. [@pybiber]

The contextual rules distinguish an adverbial attachment from modification of a noun or pronoun. In a chain beginning with BEING or HAVING the first verb identifies the clause. A comma by itself does not resolve a detached modifier’s function.

The spaCy rule also admits VBD attached as an adjectival clause, as in *the letters sent arrived yesterday*. An initial absolute followed by a comma and a new subject is excluded.
