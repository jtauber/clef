---
tags: [verb, auxiliary, biber-1988]
unit: split auxiliary–verb sequence
---
# Split auxiliaries

An auxiliary and the next verb in its chain are separated by an adverb, as in *may soon reopen*, *has already left* or *is quietly working*.

## Conventions

- Mark the auxiliary and the next verb as pieces of one occurrence. Count each split once, regardless of how many adverbs occupy the gap.
- Include a separate negator such as *not* in the gap. A contracted negative alone, as in *didn’t leave*, supplies no intervening word.
- The following verb may itself be an auxiliary. In *will soon be repaired*, mark WILL and BE. Exclude an auxiliary followed only by an adjective or an elided verb.

## Notes

Feature 63 in section N of [@biber_1988, p. 244]. The formula specifies VB, defined as a base form on p. 222, but Biber illustrates it with a passive ending in *shown*. The rule follows the formula. Thus *will soon open* matches, while *was recently opened* and *has already left* are genuine occurrences that the rule can miss.

CLEF anchors on the next verb. Both rules look for an auxiliary dependency or a modal tag on an auxiliary. UD uses `aux:pass` for the passive and spaCy uses `auxpass`. In *the girl who was there left early*, WAS belongs to the relative clause. Its part-of-speech tag alone could suggest a split before LEFT. The dependency check rules this out.

The next verb can itself be an auxiliary, as in *has just been promoted*. The gap can contain several adverbs, including coordinated adverbs. Infinitival TO is excluded even when the parser attaches it as an auxiliary. A participle tagged as an adjective can be missed, and a parser that splits *cannot* into CAN and NOT makes it indistinguishable here from *can not*.

CLEF treats HAD BETTER as one modal expression, as in the [past-tense conventions](../past-tense/feature.md). In *you had better go*, BETTER is part of the modal. In *you had better not go*, NOT separates the modal from GO.

MAT 1.3.2 marks the auxiliary with SPAU. After one or two intervening adverbs it accepts any tag beginning with V. This includes *was recently opened* and *has already left*. MAT misses *did not wait* because NOT has already received a negation tag. [@mat]

Pybiber’s `f_63_split_auxiliary` counts *was recently opened* when WAS is labelled `auxpass`, RECENTLY is an adverb and OPENED is a verb. It also counts *to quietly leave* when TO is labelled `aux`, even though the catalogue treats it as a split infinitive only. [@pybiber]

Split auxiliaries are unsupported as a separate MFTE 1.6.0.2 count. MFTE adds `SPLIT` to WILL in *will soon open*. The same column also counts [split infinitives](../split-infinitives/feature.md) such as *to quietly leave*. The auxiliary DO tag `DOAUX` can occur without a split. [@mfte]
