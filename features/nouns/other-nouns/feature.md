---
tags: [noun, biber-1988]
unit: noun word
---
# Other nouns

Noun uses other than nominalizations and gerunds, including common and proper nouns, as in *the dog*, *two houses* and *London*.

## Conventions

- Count each noun word once, including plural nouns, proper nouns and nouns modifying other nouns. *Student exchange* contains two occurrences.
- Count the noun words of a multiword name separately, such as *New York*, when they function together as a proper name.
- Exclude nominalizations and nominal participle forms under their respective feature definitions, even when the Biber suffix detector misses them.
- Exclude pronouns, adjectives, verbal uses and mentions of word forms. A noun sharing a suffix with the nominalization rule still counts if it is not a nominalization, as with *cement*, *moment* and *city*.
- Mark only the noun word; leave possessive endings and other surrounding material outside the marked piece.

## Notes

Feature 16, total other nouns, in section E of [@biber_1988, p. 228]. Biber counts dictionary nouns apart from nominalizations and gerunds. CLEF does not have his original dictionary and tagging pipeline. The Biber reconstruction uses supplied Penn noun tags (NN, NNS, NNP and NNPS) as an explicit approximation to that lookup.

The rule excludes detections from nominalizations/biber and gerunds/biber. This follows the source's residual counting procedure, so errors in those detections propagate here: a suffix false positive removes a genuine other noun, while a missed nominalization can remain. Human gerund annotations must cover the whole input text before this rule is evaluated, even if a parser labels every gerund as VBG or finds no noun candidates. Missing annotation does not establish that there are no gerunds. Parser errors and disagreements with the unavailable dictionary remain additional limits.

The contextual alternatives use the same Penn noun candidates and Biber nominalization suffix exclusion, replacing the manual gerund exclusion with `gerunds/contextual` or `gerunds/contextual-spacy`. They run automatically on the corresponding dependency scheme. The gerund detector's errors propagate into this residual category: for example, treating an object-denoting *building* or *painting* as a gerund removes a genuine other noun. These are CLEF proposals; the Biber rule still requires independently supplied manual gerund results.

The pybiber reconstruction starts with UPOS NOUN or PROPN tokens without an ASCII hyphen. It excludes pybiber nominalizations and only the NOUN-tagged subset of pybiber gerunds: a proper name can count in both pybiber's gerund and other-noun categories. Its exclusion lists leave forms such as *attention* and *wrongdoing* in this residual category. The source subtracts document totals rather than individual tokens, so a hyphenated nominalization or noun-tagged gerund can reduce the count of unrelated nouns even though it was never in the starting noun total. CLEF preserves the token-level classifications and documents that arithmetic as a reconstruction difference [@pybiber].

The MAT reconstruction follows its final NN category, combining singular, plural and proper-noun tags after excluding MAT's own nominalizations, gerunds and other retagged forms. It runs automatically. Source quirks propagate here too: nominalization suffix matches remove *cement* and *city*, the gerund heuristic can remove *painting*, and lexical passes remove noun uses of *May*, *can* and *US*. Conjunct phrases can also lose noun words, even in *for example sentences*. The subordinator sequences *as long as* and *as soon as* remove noun candidates at all three positions, regardless of their supplied tags. The hedge pass removes noun-tagged *kind* and *sort* in expressions such as *was kind of strange*, while a preceding determiner in *a kind of charm* blocks that removal. Its preceding-token check accounts for selected earlier lexical retagging; other contextual interactions remain documented limits. Conditional emphatic retagging also removes DO forms before a verb tag and REAL/SO before an adjective tag, even when the candidate has a noun tag: *do* in *A do followed the wedding* is therefore excluded, reproducing MAT's error. The discourse-particle pass removes *well*, *now*, *anyhow* and *anyways* after a punctuation tag, even with supplied noun tags; ordinary noun uses such as *a well* remain. The separate TO correction excludes noun-tagged *to* before MAT's listed nominal contexts, as in *to school*, while preserving its distinction from a following verb. Its earlier position in the pipeline is also reflected in the emphatic and hedge checks. The rule documents which retagging passes are represented and which remain approximation limits [@mat].

The MFTE reconstruction counts the extended tag NNother. MFTE assigns it to a common noun still bearing only the base NN tag after compound, semantic-class, nominalization and stance tagging. This gives a narrower residual category than Biber’s. In *student exchange*, MFTE assigns *student* to its human noun class and *exchange* to its compound category, so neither counts. Noun-tagged *singing* can count because MFTE disables gerund tagging. The rule note describes the remaining limits of reconstructing the earlier passes [@mfte].
