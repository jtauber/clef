---
tags: [coordination, biber-1988]
unit: phrasal coordinator
---
# Phrasal coordination

An occurrence of *and* joining words or phrases that serve the same function within a clause, as in *bread and cheese* or *on the platform and by the gate*.

## Conventions

- Mark each coordinating AND once. A list with a single AND counts once, even if a comma precedes it.
- Include coordinated predicates sharing a subject. In *the pilot waved and smiled*, both verbs have the same subject.
- Include longer phrases even when their heads are separated from AND by other words.
- Exclude AND joining clauses, including two subordinate clauses. Other coordinators such as OR and BUT fall outside this feature.

## Notes

Feature 64 in section O of [@biber_1988, p. 245]. Table 4.4 (p. 75) pairs nouns with nouns, adjectives with adjectives, verbs with verbs and adverbs with adverbs. The rule tests the words immediately beside AND. In *the map and the compass*, the second THE intervenes, so the rule misses the coordination. Biber’s discussion of texts 7.12 and 7.13 (p. 145) includes longer noun phrases and prepositional phrases of this kind.

CLEF uses the dependency analysis to find the coordinated phrases. In *she brought the map and the compass*, UD attaches AND to COMPASS and spaCy attaches it to MAP. The UD rule checks the conjunct that carries AND. The spaCy rule looks to the right for the next conjunct before a new subject or another coordinator. Both rules also recognise some parallel modifiers and shared complements, as in *slowly and carefully lift* and *can and will help*.

A shared subject allows phrasal coordination inside a subordinate clause. In *the guest who waved and smiled*, WHO is the subject of both predicates. In *I knew that Jo had arrived and that Kim was waiting*, the two complements have separate subjects. Neither section O feature counts that AND. The UD rule excludes a conjunct with its own subject or expletive. The spaCy rule also checks [independent clause coordination](../independent-clause-coordination/feature.md) to exclude cases where the verb comes before the subject.

Attachment and tagging errors can change the result. In *the first bell rang and then the second rang*, spaCy analyses both instances of RANG as nouns. Its contextual rule consequently counts AND as phrasal.

Two adjacent nouns can also belong to different clauses. In *Ruth played the flute and Max played the drums*, FLUTE ends the first object and MAX begins the second clause.

MAT counts AND as PHC between two adverbs, two adjectives, two verbs or two nouns [@mat]. In *the path was steep and narrow*, MAT has already tagged STEEP as a predicative adjective when it reaches AND. STEEP still pairs with NARROW, and the PHC tag on AND then lets MAT classify NARROW as predicative too.

The order of the tests matters for adverbs. Given two RB tags, *early and quietly* loses the match because EARLY has already become TIME. In *quietly and early*, MAT reaches AND while EARLY still has its adverb tag. A later clause coordination match replaces PHC on the same AND.

Pybiber’s `f_64_phrasal_coordination` counts a token tagged `CC` between two common nouns, two verbs, two adjectives or two adverbs [@pybiber]. It uses the universal part-of-speech tags on either side. In *Mina and Jo shared a cabin*, both names have the tag `PROPN`, so pybiber misses AND. In *the bag was small but heavy*, it counts BUT between two adjectives.

MFTE’s optional constituency pass counts `CCPhrs` between matching tree labels beginning with N, V, JJ or RB [@mfte]. In *Mina and Jo shared a cabin*, the two `NNP` labels qualify. In *the pilot raised a hand and smiled*, the words beside AND have different tags, but *raised a hand* and *smiled* are both verb phrases (`VP`). MFTE counts AND in both examples.

Matching labels alone are insufficient. In *we waited on the platform and by the gate*, the two prepositional phrases have the label `PP`, which falls outside MFTE’s list.
