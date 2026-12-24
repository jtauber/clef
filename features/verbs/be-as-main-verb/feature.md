---
tags: [verb, biber-1988]
unit: non-auxiliary BE form
---
# BE as main verb

Forms of BE serving as the predicating verb, rather than as a passive or progressive auxiliary: for example, *she is a teacher*, *the room is quiet*, *they are outside* and *there is a problem*.

## Conventions

- Include copular uses with nominal, adjectival, adverbial and prepositional complements, and existential uses of BE. Existential THERE is counted independently by its own feature; the two features identify different words.
- Include finite and non-finite forms, imperatives, questions, embedded clauses and contractions. In an auxiliary chain, mark the non-auxiliary BE only: *has [been] quiet*, *is [being] careful*.
- Count each overt non-auxiliary BE once. Coordinated complements with a shared BE count once; repeated BE forms count separately.
- Elliptical BE counts when the understood predicate is copular or existential. BE standing for a passive or progressive auxiliary remains excluded.
- Exclude BE forming a passive or progressive construction, and BE in prospective or obligation constructions such as *is going to leave* and *is to report tomorrow*.
- Mark only the BE form, including its contracted realization: *she['s] ready*, *they[’re] here*. Leave negation outside the marked piece: *she [is]n't ready*.
- Exclude possessive *'s*, other verbs and mentions of BE as a word. Mark genuinely unresolved copular/passive readings as unresolved.

## Notes

The CLEF contextual rules count the BE that supplies the predication. In *there is going to be a delay*, they count the second BE. UD usually attaches a copula to its complement, while spaCy usually makes BE the head. In *I was ready, and Jo was too*, the coordinated BE can inherit the first predication. In *the first parcel was delivered, and the second was too*, it stands for a passive auxiliary. More distant ellipsis can require information beyond the sentence.

Both rules exclude BE governing an infinitive of the *we are to leave* type. The same dependency configuration occurs in *our plan is to leave*. Here the infinitive gives the content of the plan and the annotated copular IS is missed.

Feature 19 in section G of [@biber_1988, p. 229]. The biber rule tests BE followed immediately by one of five categories: determiner, possessive pronoun, address title, preposition or adjective. It does not test dependencies or exclude existential THERE contexts.

The reconstruction uses Penn tags for the broad grammatical categories, the printed POSSPRO forms, and a limited inline approximation for TITLE, whose inventory is not supplied. The rule notes identify these choices and reuse the BE inventory established for the Biber passive rules. These choices do not recreate Biber's dictionary or original disambiguation.

The linguistic definition is broader than this positional test. The rule can miss bare noun or ordinary proper-name complements, adverbial complements, elliptical uses, and BE separated from its complement by an adverb or negation. It omits contracted *'s*, which is not in the printed BE category. Conversely, an inverted auxiliary followed by a qualifying subject word can match. Approximating PREP with IN/TO also admits infinitival TO, so the reconstruction can count an obligation construction. The examples retain these misses and false positives rather than broadening or correcting the Biber detector.

MAT 1.3.2 [@mat] marks BEMA on BE before selected grammatical categories, allowing one intervening adverb or negator. It accepts contracted *'s* with a VBZ-prefixed tag and uses its own preposition and quantifier retagging. Conditional TO correction distinguishes *is to report* from *is to the north*: an infinitival VB alone does not turn TO into a qualifying preposition. Following modifiers such as *very* and *really* still have their input adverb tags when BE is tested; their retagging occurs later.

Unlike the Biber rule, MAT excludes BE when either of the two preceding tokens has an EX-prefixed tag. Existential BE remains part of this feature's definition, so *there is a problem* is an intentional MAT miss rather than a change to the annotations. More distant THERE does not trigger that exclusion. The reconstruction removes an EX blocker when MAT's earlier lexical passes replace it: TODAY supplied as EX becomes TIME before a following BE is tested. Late retagging is kept separate: VERY still blocks BE at this point, although it later becomes AMP and is excluded from the final existential-THERE count. The rule notes describe conditional TO and SOON handling, remaining retagging limits and how negative indices read the final tokens at document start.

Pybiber 0.3.1 [@pybiber] defaults to counting finite BE at the sentence root. In *I know she is ready*, spaCy labels *is* as an embedded complement (`ccomp`), so the default count is zero. Setting `strict_be_main_verb=False` in pybiber includes that embedded BE. The catalogue’s `pybiber` rule uses the public default.

MFTE 1.6.0.2 reports BEMA in both its basic and extended counts. It excludes BE when its auxiliary test succeeds or an EX-prefixed tag occurs in either of the two preceding positions. Its earlier ABLE pass can put BEMA on an intervening word. In *she is still able to work*, MFTE counts both *is* and *still*. [@mfte]

In *Were you able to finish the repairs?*, MFTE counts only *Were*. In *How were you able to finish the repairs?*, it also counts *you*. The ABLE pass requires a lowercase form of BE and lowercase *to*, but accepts any capitalization of *able* or *unable*. When the test succeeds, MFTE marks the word immediately before the adjective. Its general main-verb test counts *were* in either question.

In *a permit is therefore required* and *the team is therefore working late*, BE is an auxiliary. MFTE changes *therefore* to a causal connector before testing for passives and progressives. Neither test accepts the new tag, so MFTE counts *is* in both sentences. In *the team is therefore ready*, the adjective *ready* is a predicative complement and *is* counts independently of the connector.

The passive in *the request was likewise rejected* and the progressive in *the team was likewise working late* both use auxiliary BE. MFTE assigns ELAB to *likewise* and loses the intervening adverb tag that would identify BE as an auxiliary. It counts *was* in both, just as it does in the copular *the team was likewise ready*.

In *the proposal was very well received by the committee* and *the proposal was fairly well received by the committee*, the committee received the proposal. Both clauses are passive and *was* is an auxiliary in each. MFTE keeps the adverb tag on *well* after *very* but assigns the discourse marker tag DMA after *fairly*. Its passive test cannot cross DMA, so it counts *was* as a main verb in the second sentence.

In *the book was also later translated into German* and *the book was later also translated into German*, *was* is a passive auxiliary in both orders. MFTE assigns CC to *also* before it checks for a passive. It accepts CC immediately before *translated* but rejects it before *later*, so it counts *was* as a main verb only in the first order. Its progressive test allows CC in either position.

In *he was neither prosecuted nor arrested*, *was* is a passive auxiliary. In *the title is neither patronizing nor jocose*, *is* links the subject to two adjectives. MFTE assigns the negation tag XX0 to *neither* and *nor*, so a VBG tag on *patronizing* can make the second sentence look progressive. In *it was no use arguing*, MFTE assigns XX0 to *no* before the noun *use*. Its progressive test can cross both of those tags and miss the copular *was*.

In *the book was far better received by critics*, *better* modifies *received* and *was* is a passive auxiliary. In *the book was far better*, *better* describes the book and *was* is copular. MFTE assigns EMPH to *far* or *way* before either use of *better*. Its passive test cannot cross EMPH in the first of two intervening positions, so it counts *was* in both sentences.

Compare *they were so busily painting the fence* with *they were so busy painting the fence*. In the first, *busily* modifies *painting* and *were* marks the progressive. In the second, *busy* describes the subject and *were* is copular. MFTE tags *so* as an emphatic in both. Its progressive test accepts the adverb after *so* but rejects the adjective. In *the plan is so far working well*, *far* prevents the emphatic tag and MFTE misses the progressive.
