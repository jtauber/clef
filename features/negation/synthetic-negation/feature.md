---
tags: [negation, biber-1988]
unit: synthetic negator
---
# Synthetic negation

An occurrence of *no* in a phrase such as *no trains* or *no easier*, or of the negative words *neither* and *nor*.

## Conventions

- Mark NO when it negates a noun phrase or modifies an adjective or quantifier. In *no spare key*, mark NO alone.
- Mark NO in both *no one* and *no-one*. The whole expression also counts as an [indefinite pronoun](../../pronouns/indefinite-pronouns/feature.md).
- In *no less demanding*, NO modifies the degree of the adjective. Exclude the temporal adverbial *no longer* in *we no longer live there*.
- Count NEITHER and NOR separately, including both words in *neither rain nor snow*. Either can also occur alone.
- Exclude NO as a reply. In *No, there’s no spare key*, only the second NO counts.
- Exclude NO when it names a choice, as in *the no vote*, or forms part of a compound adjective such as *no-nonsense*.
- Exclude mentions of the words themselves and other negative expressions such as *nothing*, *never* and *not*.

## Notes

Feature 66 in section P of [@biber_1988, pp. 75, 245]. Biber requires a quantifier, adjective or noun immediately after NO. We interpret QUANT in this test as the list labelled QUAN on p. 223. Numerals form a separate class. In *no two keys are alike*, NO negates the noun phrase, but a numeral tag on TWO prevents a match.

The test usually excludes a reply when punctuation follows NO. In *No thanks*, THANKS can have a noun tag just as it does in *No thanks were necessary*. The tag alone cannot distinguish the two readings.

CLEF’s contextual rule uses the tag on NO itself. A determiner can introduce *no two keys* or *no very convincing explanation*. When NO has an adverb tag, the rule looks for an adjective or a quantity expression, as in *no easier* and *no less demanding*. NEITHER and NOR can occur in several grammatical roles, so the rule accepts either spelling independently of its tag.

The rule treats *No thanks* at the start of a sentence or quotation as a refusal when the phrase ends there or punctuation follows. In *we got no thanks*, the same words form the object. In *no thanks were necessary*, spaCy tags NO as an interjection. The plural noun and finite verb provide evidence for a subject. Missing punctuation can leave the intended reading unclear.

Quotation marks alone allow both uses and mentions. In *the word “neither” was underlined, but neither answer was correct*, the label *word* excludes only the first NEITHER. A description such as *“neither” has seven letters* also signals a mention. Other mentions may still count.

MAT 1.3.2 assigns SYNE to NEITHER and NOR independently. It assigns SYNE to NO before a noun or adjective, including a predicative adjective. In *the second attempt was no easier*, EASIER qualifies whether it still has its comparative adjective tag or MAT has already marked it as predicative. [@mat]

MAT retags FEW as a quantifier before testing NO in *no few attempts*. The quantifier itself licenses NO in Biber’s rule. In *no little concern*, LITTLE keeps its adjective tag and both rules match.

Pybiber’s `f_66_neg_synthetic` counts NEITHER and NOR separately and tests the next tag after NO [@pybiber]. In *no few attempts*, spaCy tags FEW as an adjective (`JJ`), so pybiber counts NO. In *no all-night bus service*, spaCy tags ALL as an adverb (`RB`). Biber’s quantifier list includes ALL, but pybiber misses NO.

Synthetic negation is unsupported as a separate MFTE 1.6.0.2 count [@mfte]. In *neither rain nor snow*, NEITHER and NOR each receive `XX0`. The same column counts [analytic negation](../analytic-negation/feature.md), including NOT and its contracted forms.

In *no easier*, MFTE tags NO as `XX0`. In *no few attempts*, an earlier rule has already tagged FEW as a quantifier (`QUAN`). MFTE treats NO as a discourse particle (`DMA`) and leaves it out of the negation count.
