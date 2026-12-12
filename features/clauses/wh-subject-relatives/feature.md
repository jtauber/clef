---
tags: [clause, subordination, biber-1988]
unit: clause
---
# WH relatives on subject position

Relative clauses introduced by a WH relative word in which the relativized position is the subject, as in *the gardener who planted the tree*.

## Conventions

- Count each clause once and mark its WH-word.
- Include restrictive and non-restrictive relatives and subject phrases beginning with WHOSE or WHICH.
- Exclude direct and embedded questions, fused relatives without a nominal antecedent, object relatives and sentence relatives referring to a whole proposition.
- WHOSE may introduce a subject noun phrase; mark WHOSE, not the following noun.

## Notes

Feature 31 in section H3 of [@biber_1988, p. 235].

Biber uses a local word-order test with two words before the antecedent noun and a positional ASK/TELL exclusion. Those requirements remain in the rule. They can miss short subject relatives and count some indirect questions. WHOSE plus a subject noun also falls outside the printed immediate verb context.

MAT 1.3.2 tests for a verbal cue after zero to two RB/XX0 tokens. A form of ASK or TELL exactly three tokens before the WH-word blocks the tag. [@mat]

Pybiber 0.3.1 looks for a W-tagged subject after a nominal cue. Lowercase *who* can also follow punctuation after that cue, as in *the gardener, who planted the tree* [@pybiber]. The ASK/TELL exclusion checks the lemma two tokens before the WH-word. In *I asked the gardener who planted the tree*, that token is THE, so pybiber counts the embedded question.

Unsupported for MFTE 1.6.0.2. WHSC groups WH subordinate clauses without identifying the role or antecedent of the relative expression. Neither its basic columns nor its extended stance categories give a separate count for this feature. [@mfte]

The contextual rules use the relative predicate’s nominal antecedent and the role of the WH phrase. After ASK and an addressee, they prefer an embedded-question reading. A genuinely relative clause after ASK can have the same words.
