---
tags: [pronoun, third-person, biber-1988]
unit: personal-pronoun form
---
# Third-person personal pronouns

Personal-pronoun forms in the *he*, *she* and *they* paradigms, including possessive and reflexive forms.

## Conventions

- Subject and object forms count: *he*, *she*, *they*, *him*, *her* and *them*.
- Dependent and independent possessives count: *her book*, *their books*, *the book is hers*, *the books are theirs*. Both uses of *his* count.
- Reflexive and emphatic uses count: *she hurt herself*, *they themselves checked it*.
- Singular *they* and its associated forms count, including reflexive *themself*.
- Uses referring to animals and things count, as in *the ship lost her mast*.
- *It*, *its* and *itself* are outside this feature's scope.
- Contracted forms count once. Mark the pronoun part: *[She]'s*, *[They]'re*.
- Mentions of word forms do not count: *he* named as a word.

## Notes

Feature 8 in [@biber_1988, p. 225]. The printed inventory omits *hers*, *theirs* and *themself*, which count under CLEF's conventions. Biber places the separate *it* feature in C2.

The contextual rule includes HERS, THEIRS and THEMSELF, while keeping IT separate. Pronoun tags identify ordinary forms; limited noun/adjective-tag allowances accommodate distinctive possessives and reflexives. It supports common auxiliary contractions and excludes single-token quoted mentions after selected metalinguistic labels. The allowances can overcount homographs, and the mention heuristic is not a complete distinction between use and mention.

The biber rule uses word forms without a POS test. It recognises the pronoun as a separate token or fused with common contracted auxiliaries. It cannot distinguish a use of a pronoun from a mention of its word form.

The MAT reconstruction uses the same eleven base forms, retaining the omissions of *hers*, *theirs* and *themself*. It uses MAT's word-boundary matching without a pronoun-tag test. Split HE/SHE/THEY contractions count on the pronoun; fused contractions are not expanded by this tagging pass.

Pybiber uses the same eleven forms with a PRP-prefixed tag, retaining the omissions of *hers*, *theirs* and *themself*. It treats the IT paradigm separately, uses word-boundary matching and supplies no contraction expansion. The rule documents punctuation replacement and the limits of keeping form and tag separate [@pybiber].

MFTE's PP3t, PP3f and PP3m categories include *theirs*, *hers* and *themself*. The reconstruction combines those three categories, preserving their lexical matching without a pronoun-tag requirement. A separate branch accepts *em* preceded within its token by a non-word character, with a PRP-prefixed tag: *'em*, *’em* and *-em* can count, while bare *em* does not. These are source regex conditions rather than a general contraction analysis; IT forms remain separate [@mfte].
