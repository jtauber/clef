---
tags: [adverb, degree, biber-1988]
unit: amplifier
---
# Amplifiers

A degree word that increases the intensity or completeness of a property, action or state, as in *extremely quiet* or *utterly failed*.

## Conventions

- Mark each degree word, leaving the expression it modifies outside the brackets. In *very, very quiet*, both occurrences count.
- Count VERY when it intensifies a property, as in *the very old key*. In *the very key I needed* it identifies the key. In *my very first visit* it emphasises order.
- Count ALTOGETHER when it means *completely*. Exclude a summary of what precedes and the sense *in total*.
- Count PERFECTLY when it expresses degree or completeness. In *she played the sonata perfectly*, it describes how well she played.
- Count ABSOLUTELY and TOTALLY when they intensify another expression. A separate reply expressing agreement falls outside the feature.

## Notes

CLEF’s contextual rule uses Biber’s sixteen forms and adds DRASTICALLY for the magnitude of a change, as in *the leak drastically reduced the pressure*. It usually requires an adverb tag. Stanza can tag VERY as an adjective in *the very old key*, while spaCy can tag it as an adverb in *the very key I needed*. The rule checks the following word as well. If the parser takes KEY itself to be an adjective, the rule can still count identifying VERY.

The rule reuses the contextual conjunct rule to recognise summaries introduced by ALTOGETHER. A nearby numeral or a question about quantity suggests a total. Thus *the signal disappeared altogether* contains an amplifier and *we sold ten tickets altogether* contains an adverb of quantity. For PERFECTLY, phrase position helps distinguish degree from manner. A phrase-final PERFECTLY usually describes a performance, though it can express completeness after a verb such as UNDERSTAND.

Biber lists sixteen forms for feature 48 [@biber_1988, p. 240]. They also supply the amplifier exclusion in his total-adverbs rule (no. 42).

MAT’s final AMP pass counts each listed form regardless of its sense. This includes ALTOGETHER both in *altogether different* and in the discourse use *Altogether, the evidence points to a leak* [@mat].

Pybiber includes DRASTICALLY and DEFINITELY. ALTOGETHER at the start of a document counts as an amplifier. After a token labelled as punctuation it counts as a conjunct [@pybiber].

MFTE reports `AMP` for the late spelling-based pass. It counts VERY even in *the very book I meant* and ALTOGETHER even when it introduces a summary. ESPECIALLY and SORELY are in its inventory. DRASTICALLY is absent. [@mfte]
