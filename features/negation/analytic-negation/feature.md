---
tags: [negation, biber-1988]
unit: analytic negator
---
# Analytic negation

An occurrence of *not* or its contracted form *n’t*, as in *we did not leave* or *we didn’t leave*.

## Conventions

- Mark NOT wherever it expresses negation, including *not yet*, *I hope not* and *not to worry*.
- Mark just the negative part of a word, as in *did[n’t]* and *can[not]*. Count it once whether the tokenizer splits the word or keeps it whole.
- Each negator counts separately, even in *I couldn’t not tell her*.
- Exclude mentions of the word itself and other negative expressions such as *never*, *no*, *neither* and *nor*.

## Notes

Feature 67 in section P of [@biber_1988, pp. 75, 245]. Biber includes contracted forms of NOT. His auxiliary lists on p. 222 give examples such as *isn’t*, *can’t* and *won’t*. The rule also treats *cannot* as CAN plus NOT, following the convention for possibility modals (no. 52).

A negative contraction such as *didn’t* also counts under contractions (no. 59). In *she’s not ready*, ’S supplies the contraction and NOT supplies the negation.

CLEF’s contextual rule reuses the Biber reconstruction’s spelling tests. This keeps *I hope not*, *not yet* and contracted forms with unexpected tags. In *she needn’t wait*, spaCy tags N’T as a noun. The rule still finds the negative ending.

The rule excludes quoted forms after labels such as *word* and *contraction*, and when the following words give a letter count. In *the word “not” is not a noun*, only the second NOT counts. The same test allows for a tokenizer that splits *wouldn’t’ve* into WOULD, N’T and ’VE.

After *write* or *mean*, the rule treats a quotation consisting of NOT alone as a mention. It counts NOT in *he wrote “do not enter” on the door*. Mentions without a local cue can still count.

MAT 1.3.2 assigns XX0 to NOT or *n't* with an adverb tag beginning with RB. In *we didn't find a key*, a separate *n't* tagged RB receives both XX0 and the contraction marker CONT. A curly apostrophe prevents the match. In *I couldn’t not tell her*, MAT counts only the second negator. [@mat]

Tokenization matters for *cannot*. MAT counts NOT tagged RB when the parser splits CAN and NOT. With a single token, the N of NOT has no preceding word boundary.

Pybiber’s `f_67_neg_analytic` counts NOT and the ending *n't* regardless of their grammatical tags [@pybiber]. It counts *didn't* whether it arrives as one token or two. In *cannot*, it needs a separate NOT. Pybiber converts curly apostrophes to straight ones when parsing raw text. Given the existing spaCy tokens for *I couldn’t not tell her*, the counter sees a curly apostrophe and counts only the second negator.

Analytic negation is unsupported as a separate MFTE 1.6.0.2 count [@mfte]. MFTE recognizes both *n't* and *n’t* as separate tokens. In *I couldn’t not tell her*, it gives *n’t* and NOT the tag `XX0`. This count also includes [synthetic negation](../synthetic-negation/feature.md). MFTE reports one `XX0` in *we did not find a key* and one in *we found no spare key*.
