---
tags: [clause, subordination, biber-1988]
unit: clause
---
# Present participle clauses

Detached clauses headed by a present participle and functioning adverbially, as in *carrying a lantern, she entered the cellar*.

## Conventions

- Count each detached adverbial clause once and mark its first participle verb.
- Include initial, medial and final clauses. In a perfect or passive chain such as HAVING FINISHED or BEING WATCHED, mark HAVING or BEING only.
- Exclude progressive verb phrases, nominal gerunds, attributive adjectives and reduced relatives modifying a noun.
- Separate coordinated clauses count separately; coordinated verbs sharing one clause count once.

## Notes

Feature 25 in section H2 of [@biber_1988, p. 233].

Biber identifies detached adverbial clauses and explicitly edits their grammatical function by hand. The `biber` rule represents that review. The separate `biber-candidates` rule retains the printed local pattern, with sentence start standing in for an initial tone-unit boundary. Its raw output is not the final Biber method.

MAT 1.3.2 assigns PRESP automatically to VBG between a punctuation tag and a listed follower. The annotated examples distinguish detached clauses from nominal and complement uses. [@mat]

Pybiber 0.3.1 counts a VBG tagged `advcl` or `ccomp` at document start or immediately after a token labelled `punct`. In *carrying a lantern, she entered the cellar*, CARRYING qualifies at document start. The same test can count a quoted complement, as in *we heard him say, “Going once.”* [@pybiber]
