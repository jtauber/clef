---
tags: [tense, biber-1988]
unit: finite verb form
---
# Present tense

Finite verbs in present tense form: the third person singular *-s* form (*she knows*, *is*, *has*) and the other present forms (*they know*, *am*, *are*).

## Conventions

- Auxiliaries count: *is* in *is waiting*, *has* in *has left*, *does* in *does not know*. The verb after the auxiliary does not.
- Count *'s*, *'m*, *'re* and *'ve* when they stand for finite IS, HAS, AM, ARE or HAVE. Exclude possessive *'s*, US in *let’s* and the base form HAVE in *might’ve*.
- Reduced *dunno* (DO NOT KNOW) counts once. In examples, mark *du*, the reduced finite auxiliary; *n* and *no* represent negation and the base form KNOW.
- Modal auxiliaries (*can*, *may*, *must*, *shall*, *will*) do not count. This includes NEED in *need we go?* and *we need not go*. Count finite HAVE and NEED before *to*, and lexical CAN in *they can peaches*.
- Imperatives (*Close the door*) and subjunctives (*I insist that he be told*) do not count.
- Present time reference is neither necessary nor sufficient: *the train leaves tomorrow* counts.

## Notes

[@biber_1988, p. 224] counts every verb form in his tagger's dictionary that is a base form or a third person singular present form, except infinitives. His tagset has no separate tag for the non-third-person present, which is a base form, and he does not say how imperatives and subjunctives were treated.

The default `contextual` rule starts with the Penn present tags VBP and VBZ. It reuses `contractions/contextual` to distinguish *the pilot’s ready now* from *the pilot’s ready meal*. It also counts *dunno* once whether the parser keeps it whole or splits it into *du n no*. In *she doesn’t have to leave*, only *does* counts.

In *they insist that the witness appear*, the singular subject suggests a subjunctive even if the tagger assigns VBP to *appear*. In *they insist that the witness appears*, both verbs count. With a plural subject, *appear* could be indicative or subjunctive. The rule keeps the tagger’s analysis in that case.

In *they usually let me choose the music*, *let* counts as present tense. MFTE looks only one token back from *let me* for a pronoun. The intervening *usually* leads it to treat *let* as an imperative.

In *the guard downstairs checks our tickets*, spaCy tags two consecutive words as VBZ. MFTE changes the tag on *downstairs* to PLACE before counting present tense. The reconstruction uses `place-adverbials/mfte` to exclude *downstairs* while retaining *checks*.
