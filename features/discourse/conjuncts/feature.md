---
tags: [discourse, biber-1988]
unit: linking expression
---
# Conjuncts

A word or phrase that connects one stretch of discourse to another by marking a relation such as contrast, consequence, exemplification or restatement.

## Conventions

- Mark the whole linking expression once, as in *on the other hand*.
- Distinguish a link between propositions from a modifier within one proposition. In *rather cold*, RATHER modifies COLD.
- Fixed phrases can have literal uses. In *she spoke in other words*, the context determines whether the phrase introduces a reformulation.

## Notes

Biber’s feature 45 includes single words, fixed phrases and punctuation-sensitive contexts [@biber_1988, p. 239]. ELSE, ALTOGETHER and RATHER appear both in the opening inventory and in the context formulas below it. The rule reads the formulas as qualifications on those entries.

MAT counts CONJ on the first word of a phrase. In *instead of driving*, INSTEAD counts even though the phrase introduces an alternative action. ELSE and RATHER can count after a comma without a following punctuation mark. ALTOGETHER ends up in the amplifier count, and THAT IS has no corresponding conjunct rule [@mat].

In *an item fell off the edge of the desk*, pybiber counts ITEM and EDGE because they match its patterns for I.E. and E.G. Its punctuation condition applies to ELSE, ALTOGETHER and RATHER. An initial RATHER in a new document has no preceding punctuation token [@pybiber].

MFTE 1.6.0.2 has no separate conjunct count. It assigns HOWEVER to coordinators (`CC`), THEREFORE to causal connectives (`CUZ`), and EXAMPLE in *for example* an additional elaboration tag (`ELAB`). Each column also includes other constructions, so adding them would count more than Biber’s conjuncts. [@mfte]
