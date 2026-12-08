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

Pybiber 0.3.1 counts a VBN labelled `acl` immediately after a token with UPOS `NOUN`. In *the people invited were waiting outside*, INVITED qualifies regardless of what follows it. In *anyone chosen for the team*, the preceding pronoun puts CHOSEN outside pybiber’s count. [@pybiber]
