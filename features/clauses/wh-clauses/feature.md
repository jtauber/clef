---
tags: [clause, subordination, biber-1988]
unit: clause
---
# WH-clauses

Finite subordinate WH-clauses functioning as complements of verbs, including embedded questions and fused relatives such as *know where she lives* and *believe what she says*.

## Conventions

- Count each clause once and mark its first WH-word, including WHETHER.
- Include WH-phrases with more than one word, clauses separated from the governing verb by another complement, and coordinated complements.
- Exclude direct questions, noun-modifying relatives, and WH-clauses functioning as subjects or as complements of nouns, adjectives or prepositions.
- Infinitival WH complements belong with infinitives, not this finite-clause feature.

## Notes

Feature 23 in section H1 of [@biber_1988, p. 231].

The CLEF contextual rules follow the WH-word or its containing phrase to the embedded predicate and its governing verb. The UD rule also covers fused relatives in which the WH-word is the object of the governing verb. In *I know where she met the gardener who planted the tree*, WHERE introduces the complement of KNOW and WHO introduces a relative modifying GARDENER. In *the clerk asked who bought what*, only WHO introduces a clause.

Biber's detector only tests a WH-word immediately after one of three restricted verb classes, followed by a token other than AUX. This can miss subject WH complements such as *know who is coming*, indirect-object constructions and unlisted governing verbs. The rule preserves those restrictions.

MAT 1.3.2 tags a WH-word directly after a verb from its public, private or suasive inventories. The following-token exclusion permits both a lexical verb and the end of the input. [@mat]

Pybiber 0.3.1 takes a Penn W-tagged word immediately after a VERB as a candidate, except for lowercase *which*. It then subtracts the document’s subject and object WH-relative counts, down to a minimum of zero. A relative elsewhere in the text can therefore cancel a genuine complement. CLEF reproduces that total. The subtraction does not identify which candidates to retain. [@pybiber]

MFTE 1.6.0.2 reports `WhVSTNCall` in extended mode for a listed WH-word immediately after a listed stance verb. *I know where she lives* qualifies, as does the infinitival *I know what to do*. In *the place where she lives*, WHERE can receive the basic `WHSC` tag without entering the verb-complement total. [@mfte]

In *there was no telling how she would react*, we treat *telling* as a gerund taking the finite complement *how she would react*. The annotation is the same whether a parser assigns VBG or NN to *telling*. With VBG, MFTE changes *no* to `DMA` and *telling* to `PROG`. With NN, *telling* already lacks the verb tag required by the extended pass. Both paths leave HOW out of the verb-complement count. [@mfte]

Compare *there is no point asking where he went* with *there is little point asking where he went*. Both contain the same embedded question. MFTE assigns `XX0` to *no* before the noun *point*. Its progressive test accepts `XX0` followed by a noun between BE and a present participle, so *asking* becomes `PROG` only in the first example. In *they were no longer asking where the bus stopped*, *longer* triggers the same negation tag on *no*, and the intervening adverb also permits `PROG`. [@mfte]
