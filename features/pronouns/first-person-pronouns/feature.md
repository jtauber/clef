---
tags: [pronoun, first-person, biber-1988]
unit: personal-pronoun form
---
# First-person pronouns

Personal-pronoun forms referring to the speaker or writer, alone or as part of a group, including possessive and reflexive forms.

## Conventions

- Singular and plural forms count: *I*, *me*, *we* and *us*.
- Dependent and independent possessives count: *my book*, *our books*, *the book is mine*, *the books are ours*.
- Reflexive and emphatic uses count: *I hurt myself*, *we ourselves checked it*.
- First-person forms count in quotations and in uses such as editorial *we*.
- Contracted forms count once. Mark the pronoun part: *[I]'m*, *[We]'ve*. In *let's*, mark contracted *us*: *Let['s] begin*.
- Homographs and mentions of word forms do not count: the abbreviation *US*, the Roman numeral *I*, or *I* named as a word.

## Notes

Feature 6 in [@biber_1988, p. 225]. The printed inventory omits *mine* and *ours*, which count under CLEF's conventions.

The contextual rule includes independent possessives and applies a pronoun-tag check, with limited allowances for distinctive forms that taggers label as nouns or adjectives. It supports split and common fused contractions, including contracted US in LET'S. The tag check rejects nominal US and lexical MINE when tagged correctly; numeral I and lexical MINE can still count when mistagged as pronouns. A narrow quoted-mention heuristic keeps ordinary quoted speech while excluding examples such as *the word "we"*. Other mentions and parser errors remain limits.

The biber rule uses word forms without a POS test. Its contraction patterns accept separate pronoun tokens and common fused spellings; they are an interpretation of the source's contraction instruction. Case-insensitive matching also counts the abbreviation *US* and the numeral *I*.

The MAT reconstruction uses the same eight base forms, with MAT's word-boundary matching and no pronoun-tag requirement. Unlike the biber rule, it supplies no contraction expansion: a separately tokenized I or WE counts, but a fused contraction and contracted US in *let's* do not. Its notes distinguish the tagging pass from MAT's raw-text preprocessing.

Pybiber uses the same eight base forms with a PRP-prefixed tag, so nominal *US* and numeral *I* normally fail its tag test. It retains the omissions of *mine* and *ours*. Its regex searches from a word boundary within the supplied token; contractions are not expanded. The reconstruction keeps form and tag separate and documents the resulting limits on unusual inputs [@pybiber].

MFTE's PP1S and PP1P categories add *mine* and *ours*. Most forms have no pronoun-tag requirement, but *I* and *us* have selective tag tests, and the main *us* branch excludes all-capital *US*. MFTE also handles contracted *us* through a tag-dependent fused-form pattern and a separate LET correction. The reconstruction preserves their word boundaries, capitalization and local context, including retagging that changes the LET context. Its notes distinguish these source behaviours from the remaining limits of reconstructing the sequence of tagging passes [@mfte].
