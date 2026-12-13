---
tags: [verb, modality, biber-1988]
unit: predictive modal auxiliary
---
# Predictive modals

WILL, WOULD and SHALL as modal auxiliaries. Biber groups these forms together across readings, including prediction, willingness, hypothetical consequences and habitual past actions.

## Conventions

- Mark each modal once. A shared modal in *we [will] sing and dance* counts once.
- Include questions, negatives and contractions. Mark *'ll* in *we['ll] wait*, the modal stem in *we [wo]n't wait*, and *'d* when it means WOULD.
- Exclude contracted HAD, including *she'd left* and *you'd better hurry*. Mark a genuinely ambiguous HAD/WOULD reading as unresolved.
- Exclude the name WILL and lexical or nominal WILL, as in *will the house to her* and *leave a will*. Future reference with *be going to* alone falls outside this three-form class.

## Notes

Feature 54 in section L of [@biber_1988, p. 242]. The feature entry includes contractions. Biber’s general inventory on p. 222 assigns *'ll* to MODAL and lists *'d* under HAVE. For the ambiguous *'d*, the reconstruction takes a supplied Penn MD tag as evidence of WOULD. This is a CLEF approximation. A tagger can assign MD to contracted HAD in *she'd already left*. The full forms are matched by spelling, which can count WILL in *her will*.

CLEF’s contextual rule uses capitalisation and neighbouring modal tags to distinguish *Will will bring the map* from *Will Will bring the map?* It counts the second word in the statement and the first in the question. A following base verb or contracted HAVE can identify WOULD in *she’d leave* or *he’d’ve told me*. The rule reuses [contracted perfect HAD](../contracted-perfect-had/feature.md) to exclude *she’d already left* and separately excludes *you’d better*. The reading of *I’d read the letter* remains unresolved in the examples.

MAT tests the tag on WILL. In *she left a will in the drawer*, the noun tag keeps WILL out of PRMD. In *Will will bring the map*, both saved parsers tag the name and the auxiliary MD, so MAT counts both. WOULD and SHALL qualify on spelling alone. For contracted WOULD tagged MD, MAT recognizes *'d* with a straight apostrophe and misses *’d* with a curly one. [@mat]

Pybiber counts MD-tagged WILL, WOULD and SHALL, the short stems WO and SHA, and straight-apostrophe *'ll* and *'d*. On the saved spaCy input for *she'd already left*, the MD tag on *'d* gives a predictive count for contracted HAD. In *I’d have waited for you*, the supplied curly *’d* gives zero. Pybiber’s own raw-text parser straightens that apostrophe before tagging. [@pybiber]

MFTE reports MDWS and MDWO separately. Its extended total MDPREDall also includes GTO, so *the ferry is going to leave early* contributes one occurrence on GOING. The reconstruction follows that total. Adding MDWS and MDWO alone gives the count without GTO. [@mfte]

MFTE’s correction for contracted HAD depends on the apostrophe in the supplied token. In *she'd already left*, it changes a modal tag on *'d* to past tense. In *you’d better take a coat*, the curly apostrophe leaves *’d* eligible for MDWO. [@mfte]
