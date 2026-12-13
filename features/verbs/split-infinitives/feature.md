---
tags: [verb, infinitive, biber-1988]
unit: split infinitival construction
subsumed_by: [infinitives]
---
# Split infinitives

TO-infinitives with one or more adverbs between TO and the first verb.

## Conventions

- Mark TO and the first verb as pieces of one occurrence. In *to quietly have a word*, mark TO and HAVE.
- Count one occurrence however many adverbs intervene. Include *not* and *never* in this position.
- An adverb before TO, after the first verb, or between two later verbs does not split the infinitive.

## Notes

Feature 62 in section N of [@biber_1988, p. 244]. Biber allows one or two adverbs here. His general infinitive rule (no. 24) allows at most one. A two-adverb split thus belongs to the broader infinitive feature even though its Biber detector misses it.

CLEF anchors on the first base-form verb after infinitival TO. Both parsers use the same rule. The intervening adverbs can form a sequence or a coordination, as in *to slowly but steadily reduce costs*. In *to just have arrived*, JUST separates TO and HAVE. In *to have just arrived*, JUST separates HAVE and ARRIVED, so the split belongs to [split auxiliaries](../split-auxiliaries/feature.md). The broader [infinitive rule](../infinitives/feature.md) includes all the split-infinitive matches.

MAT 1.3.2 marks TO with SPIN. In *to quietly leave*, the Biber rule anchors on LEAVE and MAT anchors on TO. MAT misses *to not renew* because its earlier negation pass has already taken NOT out of the adverb class. [@mat]

Pybiber’s `f_62_split_infinitive` counts TO in *to not renew* when the tags are TO RB VB. It uses only Penn tags. In *to quietly leave*, the same TO can also count as a split auxiliary when spaCy labels it `aux`. [@pybiber]

Split infinitives are unsupported as a separate MFTE 1.6.0.2 count. MFTE adds `SPLIT` to TO in *to quietly leave*. The same column also counts [split auxiliaries](../split-auxiliaries/feature.md) such as *will soon open*. The extended stance categories can include both split and unsplit infinitives. [@mfte]
