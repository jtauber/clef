---
tags: [discourse, stance, biber-1988]
unit: emphatic marker
---
# Emphatics

A word, phrase or auxiliary that gives an assertion or description extra force, as in *for sure*, *so quiet* or *I did call*.

## Conventions

- Mark the whole phrase once for FOR SURE, SUCH A, SUCH AN and A LOT. In *they really did help a lot*, REALLY, DID and A LOT each count.
- Count A LOT when it strengthens a predicate or comparison, as in *that helped a lot* or *a lot easier*. Exclude a quantity in *a lot of families* and a parcel of land in *a lot for sale*.
- Mark REAL or SO when it intensifies an adjective or adverb. In *doing so now*, SO refers back to an action.
- Mark auxiliary DO when it adds emphasis to an expressed predicate. In *who did call?* WHO is the subject and DID adds emphasis. In *who did she call?* DID forms the question.
- Count JUST when it reinforces a description or claim. Exclude recency in *she just arrived* and restriction in *just one ticket*.
- Count MOST meaning *very* and MORE in expressions such as *more than happy*. Exclude ordinary comparisons, rankings and quantities.

## Notes

CLEF’s contextual rule looks for DO before a base verb. It allows intervening adverbs and short phrases such as *in fact*. A subject or a negator between DO and the verb blocks the match. In *we do do that*, the first DO adds emphasis and the second stands for an action. The contextual pro-verb rules exclude only the first DO.

The rule uses [selected verbs](../../../lexicons/clef/a-lot-verbs.txt) to recognise A LOT expressing extent. In *that helped a lot*, Stanza can analyse LOT as the object of HELPED, while spaCy treats it as an adverbial. The verb list also allows an intervening object pronoun, as in *that helped me a lot*. The rule can miss unlisted verbs or mistake frequency for emphasis.

Word order and part-of-speech tags give limited evidence about emphasis. In particular, stress can change the reading of JUST or REALLY. The rule treats *not really* as weakening a claim. A parser can also miss the verb after DO. In *she does like tea*, the rule allows LIKE to carry a preposition tag when a personal pronoun precedes DOES and a bare noun follows LIKE.

Biber’s feature 49 combines fixed forms with adjective and verb contexts [@biber_1988, p. 241]. The printed DO + V test can also find ordinary do-support. MORE and MOST enter the published list without a sense or syntactic restriction.

MAT counts EMPH on the first word in FOR SURE, A LOT and SUCH A. It also counts REAL or SO before an adjective and forms of DO immediately before a verb, using the tags available at that point in the program. MORE normally receives EMPH. In *more or less* it subsequently receives HDG and contributes only to the hedge count [@mat].

In *that was real nice*, a normal adverb tag on REAL prevents a pybiber match. In *I did certainly send the letter*, the adverb between DID and SEND prevents the emphatic DO match [@pybiber].

MFTE’s `EMPH` includes FOR in *for sure* and DID in *I did send the letter*. On DID it retains the verb tag and adds both `DOAUX` and `EMPH`. An intervening adverb breaks the test in *I did certainly send the letter*. JUST alone gives no emphatic count. [@mfte]
