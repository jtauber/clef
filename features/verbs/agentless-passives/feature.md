---
tags: [voice, biber-1988]
unit: passive predication
subsumed_by: [passives]
---
# Agentless passives

Passive predications formed with BE or GET in which no by-phrase expresses the participant corresponding to the subject of the active construction, as in *the parcel was delivered*.

## Conventions

- Include finite and non-finite BE and GET passives, contractions, perfects and progressives, following the broader passive feature.
- An agent or cause expressed in a by-phrase makes the occurrence a by-passive instead, even when that phrase is separated from the participle or appears before the clause.
- A temporal, spatial, instrumental or manner use of *by* does not supply an agent: *was delivered by noon*, *was left by the door* and *was signed by hand* remain agentless.
- Count each coordinated passive predicate separately, including when an auxiliary is shared. A by-phrase understood with both predicates excludes both from this feature.
- Exclude active clauses, HAVE/GET causatives, adjectival and ordinary copular uses, and reduced participle clauses or modifiers without BE or GET. Mark unresolved verbal/adjectival readings as unresolved.
- Mark the passive BE or GET and its passive participle. Leave subjects, adverbs, complements and earlier auxiliaries outside the marked pieces; in *has been being watched*, mark only *being watched*.
- With a shared auxiliary, mark it with the first passive participle and mark subsequent passive participles as separate occurrences.

## Notes

Feature 17 in section F of [@biber_1988, p. 228]. It classifies passive predications by the absence of an agentive by-phrase. This is a different distinction from the choice between BE and GET: the feature is subsumed by passives, and includes occurrences of either auxiliary type.

The contextual rules start from the passive participles detected by `passives/ud` or `passives/spacy`. A participle counts here when the rule finds no agentive *by*-phrase for it. In *the report was filed by Friday*, *Friday* gives a deadline. In *the report was filed by the clerk by noon*, the agent supplied by *the clerk* excludes *filed* from this feature. The rules check each attached phrase and can share a trailing agent across a pair of coordinated participles.

An attachment label alone can mislead. Both parsers can label the location in *the package was left by the door* as an agent. The rules use the placement verb and the head of the phrase to recognize this reading. They allow a causal reading in *the guests were hit by the door*. These lexical checks cover a limited set of readings. In *the report was filed by noon by the clerk*, Stanza attaches *the clerk* to *noon*. The contextual rule consequently counts *filed* as agentless.

The Biber rule reconstructs the two printed BE sequences and excludes detections from `by-passives/biber`. It uses supplied Penn tags as approximations to Biber's categories. The rule notes explain the inventories and the treatment of bare *be*.

The resulting test is narrower than the feature definition. It misses GET passives, some questions and later coordinated predicates, and can confuse adjectives or verbs in neighbouring clauses with passive participles. Its immediate-*by* exclusion can reject an agentless passive with *by noon* or *by hand*, while retaining a passive whose agent phrase occurs later or is fronted. The examples preserve these distinctions. The original tagging and manual correction of participle functions [@biber_1988, pp. 216–217] are not reproduced.

MAT's PASS reconstruction anchors on BE and includes a split negator before a one-token subject. It also accepts contracted *'s*, without distinguishing IS from HAS, so *she's been warned* can produce two detections for one passive. Its immediate-BY exclusion has the same semantic limits as the Biber test. Earlier lexical retagging removes indefinite-pronoun subjects such as *anyone*; the rule notes distinguish these source behaviours from remaining reconstruction limits. The reconstruction applies MAT's conditional TO correction before testing any intervening or past-form slot.

Pybiber counts each token with spaCy's exact `auxpass` dependency label unless lowercase *by* occurs two or three tokens later. It has no BE or participle test, so GET can qualify and word order does not itself prevent a passive detection. Its short BY window can misclassify delayed agent phrases as agentless and non-agent phrases as agents; uppercase BY is ignored. The rule notes distinguish these source behaviours from CLEF's sentence-local boundary limit: pybiber's lookahead runs across the document.

MFTE 1.6.0.2 merges Biber’s two section F categories. It gives *delivered* the same `PASS` tag in *the parcel was delivered yesterday* and *the parcel was delivered by a courier*. Its `PGET` tag likewise covers GET passives with or without an expressed agent. Agentless passives are therefore unsupported as a separate MFTE count [@mfte].
