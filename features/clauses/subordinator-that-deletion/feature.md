---
tags: [clause, subordination, biber-1988]
unit: finite complement clause
---
# Subordinator-THAT deletion

A verb takes a finite declarative complement in which subordinator *that* could appear but is unexpressed.

## Conventions

- Count each such complement once. The gap itself occupies no characters. Mark the governing verb and the first word of the complement as two pieces of the same occurrence, as in *we [believe]₁ [both]₁ boats sank*.
- A demonstrative can be that first word. *I think that belongs here* permits *I think that that belongs here*. In *I think that it belongs here*, the subordinator is overt.
- Exclude direct quotations, omitted relative markers, embedded questions and nonfinite complements.

## Notes

Feature 60 in section N of [@biber_1988, p. 244]. Biber tests the words after a public, private or suasive verb. A subject pronoun can qualify on its own. A bare noun must immediately precede a verb or auxiliary. The reconstruction uses the published examples of the three verb classes, as in the section H1 THAT-complement rule.

In *we think she kept the key*, the Biber rule anchors on SHE. MAT 1.3.2 puts THATD on THINK. Both identify the same gap. MAT tests the subject after its earlier retagging passes. In *we believe very few tickets remain*, FEW has already become a quantifier, so it cannot fill the adjective position after VERY. [@mat]

Pybiber’s `f_60_that_deletion` also counts THINK in *we think she kept the key*. It looks up the governing verb’s lemma and tests the following tokens. In *we think she probably kept the key*, PROBABLY interrupts the required subject–verb sequence. [@pybiber]

MFTE 1.6.0.2 assigns `THATD` to THINK in *we think she kept the key* [@mfte]. It pools the 606 distinct forms in its public, private and suasive verb lists. The verb must still have a tag beginning with V. In *she has said she will come*, the perfect pass has already changed SAID to `PEAS`. All three subject patterns require a following verb or modal, so PROBABLY blocks the match in *we think she probably kept the key*.
