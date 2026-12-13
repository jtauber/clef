---
tags: [preposition, biber-1988]
unit: prepositional phrase with a stranded head
subsumed_by: [prepositional-phrases]
---
# Stranded prepositions

Prepositions whose complement is understood from another position, as in *which shelf did you leave the radio on?*

## Conventions

- Mark the preposition. Include questions, relatives, passives and infinitival clauses when the understood complement belongs to the preposition.
- A stranded preposition can precede another word. In *who did you speak to yesterday?*, TO is stranded.
- Exclude particles in phrasal verbs, prepositions followed by their complement, and infinitival TO.

## Notes

Feature 61 in section N of [@biber_1988, p. 244]. Biber tests for a preposition immediately before punctuation or a tone-unit boundary. The spelling list comes from no. 39. The rule can count the particle OFF at the end of *the plane took off*, and can miss the preposition AFTER even at the end of a question.

CLEF looks for the missing complement in the dependency analysis. In *who did you speak to yesterday?*, UD attaches TO to WHO and spaCy attaches WHO to TO. Both rules allow the time adjunct to follow. In *for whom did you wait?* the complement follows FOR, so there is no stranding.

In *the hotel we stayed at last summer*, AT goes with HOTEL. Stanza attaches AT to SUMMER but labels SUMMER an unmarked oblique of STAYED. The UD rule uses that label to recover AT. spaCy treats SUMMER as the object of AT, so its rule misses this case.

A particle tag can occur in both *a bench to sit on* and *someone to help out*. The rules use the clause type and selected verb and preposition combinations to recover cases like SIT ON and the passive *the children were looked after*. They can miss other combinations. A separate object also helps distinguish *the crate I found it in* from a phrasal verb. The [prepositional-phrase rules](../prepositional-phrases/feature.md) reuse these detections.

MAT 1.3.2 adds STPR to a preposition tagged PIN immediately before a full-stop or comma tag. A question mark can carry the full-stop tag. BESIDES is excluded. In *who did you speak to?*, the question mark supplies the boundary but TO has no following nominal to trigger the change to PIN. [@mat]

Pybiber’s `f_61_stranded_preposition` requires IN with the dependency label `prep` immediately before a single-character punctuation tag. In *I remember who you spoke to* without a final stop, TO can have both required annotations and still be missed. [@pybiber]

MFTE 1.6.0.2 reports `STPR` [@mfte]. It looks for one of 38 listed forms before a full-stop tag and excludes tags beginning with R. A question mark can supply the full-stop tag. In *that cot has already been slept in*, IN counts with spaCy’s `IN` tag and is missed with Stanza’s `RP` tag. MFTE also tests for TO tagged `TO`, but it has already changed that tag to `IN` before ordinary punctuation.
