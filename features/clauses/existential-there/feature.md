---
tags: [existential, clause, biber-1988]
unit: existential THERE
---
# Existential THERE

Non-locative *there* introducing the existence, presence or occurrence of something, as in *there is a problem* or *there remains one difficulty*.

## Conventions

- Count each existential *there* once, whether the construction is affirmative, negative, interrogative, embedded or non-finite.
- Include constructions with verbs other than BE, such as *there remains a difficulty* and *there arose a dispute*.
- Include contractions. Mark only THERE: *[There]'s a problem*. The following verb and any intervening words are context, not part of the marked occurrence.
- A shared THERE introducing coordinated noun phrases counts once. Separate existential clauses with their own THERE count separately.
- Exclude locative and deictic *there*, including fronted place expressions: *put it there*, *there you are* and *over there is the exit*.
- A sentence may contain both uses: in *there is a bench there*, only the first THERE counts. Mentions of the word do not count.

## Notes

The CLEF contextual rules count expletive THERE in questions, embedded clauses and clauses with verbs other than BE. In *we need there to be enough space*, both parsers attach THERE to *need*. Its EX tag and the attached infinitival BE clause provide a second route to detection. In *we expect there to remain a few seats*, spaCy identifies an expletive, while Stanza supplies a locative analysis and the UD rule misses it.

In *is there anyone out there?*, only the first THERE counts. The rules check for immediately preceding locative *out* or *over*, since even a fronted *out there* can receive an expletive label. They also exclude a quoted mention after a label such as *the word*.

Feature 20 in section G of [@biber_1988, p. 229]. The biber rule follows the two printed alternatives: THERE preceding BE with at most one intervening word, and the contraction *there's*. Both alternatives anchor on THERE and merge when they identify the same token.

This positional test does not require an EX tag or an expletive dependency. It can therefore count locative THERE when BE happens to follow, while missing existential constructions with other verbs, longer gaps, or inverted BE before THERE. The optional word is represented by one token containing a word character; punctuation cannot fill that slot. The rule notes describe the BE inventory and the treatment of split and fused contractions. No claim is made to reproduce Biber's original tokenizer or tagging program.

MAT 1.3.2 [@mat] instead counts the tagger's EX category. It does not apply the printed THERE-before-BE test, require a particular verb or word order, or add a dependency condition. The reconstruction therefore starts from the exact Penn EX tag and excludes lexical retagging that removes it before the final count. Detection of inverted, non-BE and distant-verb examples depends on the supplied tagger. Ordinary THERE retains EX in MAT. Lexical triggers such as TODAY, SOMEBODY and VERY supplied as EX instead lose that category. The rule notes distinguish these final-count exclusions from the earlier processing stage used by the BE-as-main-verb rule, and document remaining conditional and multiword retagging limits.

Pybiber 0.3.1 [@pybiber] counts THERE with an EX-prefixed tag, independently of the verb. In *there is a bench over there*, spaCy tags the first *there* EX and the second RB, yielding one detection. The rule notes explain the source’s word-boundary test and how reading an apparent tag inside a word can affect its counts.

MFTE 1.6.0.2 reports the final EX tag in both its basic and extended counts. An input EX can survive without a following BE. Before a modal, MFTE also changes P-tagged THERE to EX, including an RB first retagged PLACE. In *the people over there will help*, this counts a locative THERE. The correction runs after MFTE has decided which BE forms receive BEMA. [@mfte]
