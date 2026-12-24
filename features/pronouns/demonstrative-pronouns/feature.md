---
tags: [pronoun, demonstrative, biber-1988]
unit: demonstrative-pronoun form
---
# Demonstrative pronouns

*This*, *that*, *these* and *those* used as the head of a noun phrase to point to people, things or situations, as in *this matters* or *I prefer those*.

## Conventions

- Subject, object and complement uses count. The referent may be in the text or in the surrounding situation.
- A demonstrative can itself take a modifier, as in *those present*, *those near the door* and *those who stayed*.
- Mark only the pronoun. In *this book*, *those three chairs* and *these two*, the demonstrative is a [determiner](../../determiners/demonstrative-determiners/feature.md) (no. 51).
- Relative *that*, clause-introducing *that* and degree *that* do not count: *the bag that broke*, *I know that she left*, *not that tall*.
- Contracted forms count once. Mark only the pronoun part: *[That]'s*, *[That]’ll*.
- Mentions of word forms do not count.

## Notes

Feature 10 in [@biber_1988, p. 226]. This is distinct from Biber's feature 51, which excludes demonstrative pronouns.

The contextual rules use nominal-head dependency roles and POS tags to separate pronominal THIS/THAT/THESE/THOSE from determiners, relative THAT, complementizers and degree modifiers. They include standalone replies, complements, modified pronouns and coordination through one dependency edge. Separate UD and spaCy variants use their own labels.

The contextual determiner rules exclude pronouns identified here. A parser can label THOSE as a determiner in *those present voted*. The rules check for selected adjectives without a following noun. They also allow THIS or THAT as the subject before the [hedge](../../discourse/hedges/feature.md) KIND OF or SORT OF. In *was that kind of her?*, KIND describes an act of kindness and THAT remains the subject.

In short clauses such as *this matters* or *this kind of works*, a parser can tag the verb as a plural noun. The rules check the following words and use a [list of possible verb readings](../../../lexicons/clef/singular-verb-readings.txt) shared with the hedge rule. These tests can misread fragments. A fronted THAT can still be mistaken for a complementizer, and the quoted-mention check covers only a few contexts.

The biber rule reconstructs the automatic contexts that can be expressed with the current annotation layers. It uses Penn verb and modal tags for the following verb or auxiliary, and WDT as a proxy for relative *that*. It handles the separately listed *that's* in fused or split form.

Biber's tone-unit conditions and manual disambiguation are not implemented. A sentence boundary is not a substitute for a tone-unit boundary. The rule can therefore miss pronouns before intervening material or at the end of an unpunctuated utterance. It can also count non-pronominal *that* when the following token satisfies a pattern; its success depends partly on the supplied tags.

The MAT reconstruction uses local following-token tests, including commas and quotes, and selected earlier complement/relative exclusions. It also preserves MAT's separate THAT + lowercase *is* or straight-apostrophe *'s* branch, which can override those exclusions and count relative *that*. The rule notes describe the case-sensitive suffix test, tokenization limits and earlier retagging not fully reconstructed.

Pybiber requires one of the four forms, the exact tag DT, and a dependency label containing *nsubj*, *dobj* or *pobj*. It rejects a candidate after a tag beginning N or CD or containing DT. This can miss genuine pronouns after nouns and those analysed as root or attr [@pybiber].

Pybiber checks the previous tag across sentence boundaries. In *We chose plan B. This was a mistake*, spaCy tags *B.* as a single NNP token, so pybiber misses the pronoun *This*. In *We chose the second plan. This was a mistake*, the separate full stop lets *This* count. The reconstruction uses document scope for this check.

MFTE's DEMO category includes demonstrative determiners as well as pronouns. Its DT-prefixed branch therefore counts *this book* as well as *this matters*. THAT tagged IN or WDT can also count when followed by a punctuation-tagged token; otherwise earlier complement or relative retagging prevents DEMO. The reconstruction preserves that ordering, selected mention/hashtag/URL corrections and the double-punctuation correction. Its notes identify remaining limits on earlier retagging, including emoticons that change the following punctuation tag. This broader source category is evaluated against CLEF's pronoun-only conventions [@mfte].
