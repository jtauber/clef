---
tags: [discourse, biber-1988]
unit: discourse particle
---
# Discourse particles

A particle that helps organize an exchange, for instance by opening a response, changing the subject or returning to a point.

## Conventions

- Mark the particle itself, including when a speaker uses two separate particles in one turn.
- Distinguish conversational WELL in *Well, I agree* from manner WELL in *she sings well*.
- Temporal NOW can occur at the beginning of a sentence. Count it here only when it organizes the discourse.

## Notes

Feature 50 gives five forms after clause punctuation or a tone-unit boundary [@biber_1988, p. 241]. A written sentence start stands in for an initial boundary. An internal spoken boundary can lack any corresponding punctuation.

MAT counts WELL, NOW, ANYHOW and ANYWAYS as DPAR after a punctuation tag, including a comma. ANYWAY is absent from its list. A qualifying NOW loses its earlier TIME tag. MAT can read the last token as the predecessor of an initial particle. The reconstruction requires preceding punctuation within the sentence, so the two can differ on initial WELL or NOW [@mat].

Pybiber counts WELL in *I mean, well, we could always ask* when the comma is labelled punctuation. At the start of a document, *Well, I agree* gives zero. The comma after WELL does not satisfy the preceding-token test [@pybiber].

MFTE reports discourse and pragmatic markers in `DMA`, a broader category than Biber’s five particles. It counts ANYWAY even in *I would have gone anyway*, YES in *yes, I agree*, and COURSE in *of course*. The neighbouring tags distinguish initial *Well, I agree* from manner WELL in *she sings well*. NOW goes into the time-adverbial count. [@mfte]

Neither *no few attempts* nor *no special effort* contains a discourse particle. MFTE counts NO in the first phrase because it has already retagged FEW as a quantifier. In the second, SPECIAL retains its adjective tag and blocks that reading.
