---
tags: [subordinator, adverbial, subordination, biber-1988]
unit: subordinator
---
# Other adverbial subordinators

The remaining adverbial subordinators in Biber's listed inventory: SINCE, WHILE, WHILST, WHEREUPON, WHEREAS, WHEREBY, SUCH THAT, SO THAT, INASMUCH AS, FORASMUCH AS, INSOFAR AS, INSOMUCH AS, AS LONG AS and AS SOON AS. They express temporal, causal, contrastive, purpose, result and other relations.

## Conventions

- Count each subordinating expression once and mark the whole expression. The automatic anchor can fall anywhere within it.
- Include only adverbial-clause uses of the listed expressions. A listed word modifying a noun in a relative clause is outside this feature.
- Exclude nominal, prepositional and independent-adverb uses, degree comparisons and mentions.
- Unlisted subordinators such as BEFORE, AFTER and UNTIL are outside this particular inventory, even when they introduce adverbial clauses.

## Notes

Feature 38 in section H4 of [@biber_1988, p. 236].

The printed list contains SUCH THAT twice: once without a condition and once with the following-token condition also given for SO THAT. The reconstruction preserves both alternatives, so the unconditional SUCH THAT branch can still match before a noun or adjective. This is documented rather than silently corrected.

MAT 1.3.2 anchors OSUB on the first word of the expression. Its following-noun/adjective restriction applies only to SO THAT and sees the tags after basic lexical retagging. [@mat]

Pybiber counts each `SCONJ` labelled `mark`, excluding the six forms used for features 35–37. It can count BEFORE and UNTIL and anchor *as soon as* on the second AS. It accepts THAT only if the previous token’s dependency label is literally `ADV`. In *such that each row had the same total*, spaCy labels THAT `mark` but labels SUCH `advmod`, so THAT fails this test. In *such that rows had equal totals*, THAT itself has the label `det`. [@pybiber]

Unsupported for MFTE 1.6.0.2. MFTE removed OSUB and redistributes some of its expressions. For example, WHEREAS receives CONC and SO THAT can contribute to CUZ. Summing those columns would also count many expressions outside this feature. [@mfte]

The contextual rules test the listed expressions in clause-introducing contexts. They anchor a multiword subordinator on its first word, including SO in *so that children could understand*.
