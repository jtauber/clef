---
tags: [discourse, biber-1988]
unit: discourse particle
---
# Discourse particles

A particle that helps organize an exchange, for instance by opening a response, changing the subject or returning to a point.

## Conventions

- Use [Biber’s five forms](../../../lexicons/biber_1988/discourse-particles.txt). Other responses such as *yes* and *of course* fall outside this feature.
- Mark each particle separately. In *well, anyway, I must be going*, count both WELL and ANYWAY.
- Count WELL when it opens a response or marks a hesitation. In *well, how well did she sing?*, the second WELL asks about manner.
- Count NOW when it directs attention or introduces a topic or question. In *now, who's on duty now?*, the second NOW locates the shift in time.
- Count ANYHOW, ANYWAY and ANYWAYS when they resume or redirect the conversation. Exclude ANYWAY meaning *regardless* and ANYHOW describing how someone does something.

## Notes

CLEF’s contextual rule allows a pause within a clause, as in *the plan was, well, ambitious*, and a reply without a written pause, as in *well I suppose so*. Stanza and spaCy can both tag WELL as an interjection even in *well done!* and *well before dawn*. The rule checks the words and punctuation on either side of WELL.

For NOW the rule looks for a question or a cue such as *let us turn to* or *back to*. The [contextual time-adverbial rules](../../adverbials/time-adverbials/feature.md) exclude the same occurrence. A comma follows NOW in both *now, let us turn to the budget* and *now, the room is empty*. Only the first introduces a topic.

The rule uses sentence boundaries and punctuation to distinguish *well anyway we had to leave* from *she sang well anyway*. Without the speaker’s intonation or the previous turn, it can miss a topic change in *now, there are three points to consider* or a closing remark with a final ANYWAY.

Feature 50 gives five forms after clause punctuation or a tone-unit boundary [@biber_1988, p. 241]. A written sentence start stands in for an initial boundary. An internal spoken boundary can lack any corresponding punctuation.

MAT counts WELL, NOW, ANYHOW and ANYWAYS as DPAR after a punctuation tag, including a comma. ANYWAY is absent from its list. A qualifying NOW loses its earlier TIME tag. MAT can read the last token as the predecessor of an initial particle. The reconstruction requires preceding punctuation within the sentence, so the two can differ on initial WELL or NOW [@mat].

Pybiber counts WELL in *I mean, well, we could always ask* when the comma is labelled punctuation. At the start of a document, *Well, I agree* gives zero. The comma after WELL does not satisfy the preceding-token test [@pybiber].

MFTE reports discourse and pragmatic markers in `DMA`, a broader category than Biber’s five particles. It counts ANYWAY even in *I would have gone anyway*, YES in *yes, I agree*, and COURSE in *of course*. The neighbouring tags distinguish initial *Well, I agree* from manner WELL in *she sings well*. NOW goes into the time-adverbial count. [@mfte]

Neither *no few attempts* nor *no special effort* contains a discourse particle. MFTE counts NO in the first phrase because it has already retagged FEW as a quantifier. In the second, SPECIAL retains its adjective tag and blocks that reading.
