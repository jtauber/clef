---
tags: [adverbial, place, biber-1988]
unit: adverbial word
---
# Place adverbials

Single words used adverbially to indicate a physical location, direction or distance, as in *wait outside* or *walk uphill*.

## Conventions

- Each adverbial word counts once. In examples, mark only that word: *just [behind]*, *[uphill] and [north]*.
- Locative complements of *be* count: *she is inside*.
- A word introducing a prepositional phrase does not count: *outside* in *outside the station*. Multiword prepositional and noun phrases, such as *in the garden* and *a long way*, are outside this feature's scope.
- A word inside such a phrase is not counted separately: *outside* in *from outside*, and *here* and *there* in *from here or there*.
- Adjectival and nominal uses do not count: *the outside wall*, *the north of England*.
- Degree uses (*far better*) and references to positions in a text (*see above for the calculation*) do not count.
- The feature is not restricted to Biber's word list: *here* and locative *there* count. Existential *there* in *there is a problem* does not count.

## Notes

This is feature 4 in section B of [@biber_1988, p. 224]. Biber supplies a list of 42 words, drawn from Quirk et al., and explains that he excludes items with other major functions, such as *in* and *on*. The list is stored in `lexicons/biber_1988/place-adverbials.txt`.

The contextual and contextual-spacy rules are CLEF proposals using UD v2 and spaCy dependencies respectively. They use Biber's list plus *here* and *there* as candidates, then test their syntactic roles. This retains locative complements and noun-tagged directions while excluding nominal arguments, attributive uses, prepositions with complements and existential *there*. Limited coordination and degree exclusions cover contrasts such as *travel far* versus *far better* and *far too quickly*. Textual references are filtered only by explicit cues: sentence-initial *(please) see above/below*, or *above/below* attached to the reporting verbs listed in the rules.

These contextual rules remain approximations. The textual cues can also have physical readings; other textual and figurative uses can escape them. Temporal *so far* remains a possible false positive: excluding every *so far* would also remove distance uses such as *they travelled so far*. A misattached preposition can prevent exclusion of a phrase such as *from outside*. Unlisted place words are missed, and coordination is followed through only one dependency edge. The examples include these limits as well as successful contrasts.

The biber rule matches the listed forms without testing their function in context. It can therefore count non-adverbial or non-spatial uses and miss place adverbials absent from the list, including *here* and *there*.

MAT 1.3.2 [@mat] uses the same word list but excludes proper-noun tags (NNP and NNPS). Its earlier indefinite-pronoun pass removes that tag from *nowhere*, so *nowhere* still counts. The mat rule preserves this exception. Other POS tags are accepted, leaving the same contextual overcounts and lexical omissions as the biber rule. MAT's list is recorded separately in `lexicons/mat/place-adverbials.txt`.

Pybiber 0.3.1 [@pybiber] accepts the same 42 forms with an R-prefixed tag, or a subset of 15 with an I-prefixed tag. Its inventories are stored under `lexicons/pybiber/`. The pybiber rule preserves these tag-prefix and word-boundary tests and excludes tokens marked as punctuation by spaCy's dependency labels. It still counts qualifying prepositional, degree and textual uses. It tests forms and tags separately, deliberately omitting the source's matches on apparent tags inside unusual forms such as *west_rb* and *outside_in*. Its notes document these reconstruction differences and the limits of reconstructing counts as token anchors.

MFTE 1.6.0.2 [@mfte] expands the inventory to include *here*, adverb-tagged *there*, and further directional and indefinite place forms. Some forms require an RB-prefixed tag; *offline* requires an N-prefixed tag. It excludes NNP-prefixed tags, including on *nowhere*, when those tags survive earlier retagging. The reconstruction accounts for mention and hashtag corrections: they can remove that exclusion from *here*, but also remove the RB tag needed by *outside*. Mention correction supplies the N tag needed by *offline*; subsequent hashtag or URL retagging can remove it. The three inventories under `lexicons/mfte/` distinguish unrestricted forms, RB-restricted forms and alternatives that match prefixes rather than complete words. The reconstruction preserves these lexical and tag tests and the main retagging effects on *far* and *there*. In particular, *far* in *so far* or *thus far* can become TIME rather than PLACE, while a PLACE-tagged *there* before a modal becomes EX. The notes distinguish these source behaviours from the remaining limits on earlier retagging and matching within unusual supplied forms.

In *she wandered around*, MFTE counts adverb-tagged AROUND as PLACE. In *the bag weighed around 16 pounds*, the number causes MFTE to replace the adverb tag with HDG first. In *we used around half the flour*, HALF has already become a quantifier and has the same effect. CLEF’s contextual rules can still count approximations when the parser treats AROUND as an adverb.
