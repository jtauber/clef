---
tags: [clause, subordination, biber-1988]
unit: clause
---
# Sentence relatives

Relative clauses introduced by WHICH that comment on a whole preceding clause or proposition rather than modifying a noun, as in *she resigned, which surprised us*.

## Conventions

- Count each sentence relative once and mark WHICH only.
- Include comments on events, situations and propositions, even when the immediately preceding word is a noun.
- Exclude ordinary non-restrictive relatives with nominal antecedents, restrictive relatives and questions.
- Leave the annotation unresolved when WHICH can plausibly refer either to a noun or to the whole proposition.

## Notes

Feature 34 in section H3 of [@biber_1988, p. 235].

Biber's candidate pattern is a tone-unit boundary or comma followed by WHICH. He explicitly removes ordinary non-restrictive relatives by hand. The manual `biber` rule represents that distinction; the automatic `biber-candidates` rule cannot make it.

MAT 1.3.2 counts punctuation followed immediately by WHICH, including an ordinary noun-modifying relative after a comma. Its SERE tag receives no manual review. [@mat]

Pybiber 0.3.1 counts WHICH immediately after a token with UPOS `PUNCT` [@pybiber]. Both *she resigned, which surprised us* and *the vase, which was blue, broke* qualify. The test makes no distinction between a comment on a proposition and a modifier of a noun.

Unsupported for MFTE 1.6.0.2. WHSC groups WH subordinate clauses without identifying the role or antecedent of the relative expression. Neither its basic columns nor its extended stance categories give a separate count for this feature. [@mfte]

The contextual rules use attachment to a predicate as evidence of a propositional antecedent. In *they approved the plan, which delighted the committee*, both saved parsers attach the comment to PLAN. A noun attachment alone cannot settle what delighted the committee.
