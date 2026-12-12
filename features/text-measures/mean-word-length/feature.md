---
tags: [lexical-specificity, biber-1988]
unit: letters per word
result: scalar
---
# Mean word length

The average number of orthographic letters per word in a text. Every occurrence of a word contributes its length to the average.

## Conventions

- Use every word in the text, including those after word 400. A single word supplies its own length as the mean.
- Use the orthographic words defined in [FORMAT.md](../../../FORMAT.md#text-measures). Count letters before case folding. Internal apostrophes and hyphens can join a word while adding nothing to its length. For example, *don’t* has four letters and *re-enter* has seven.
- A text with no eligible words has no mean (`null`).

## Notes

Feature 44, “word length”, in section J of [@biber_1988, p. 239]. Biber specifies orthographic letters as the unit of length and gives no sampling window for this feature.

CLEF adopts the `biber` rule as its default, using CLEF’s word-boundary and letter-counting conventions. A separate `contextual` rule would give the same result. In *We sing, and we sing*, the five words contribute 15 letters, giving a mean of 3 letters per word.

MAT 1.3.2 calculates AWL over its final tagged text [@mat; @nini_2019]. It measures the retained forms in bytes. In UTF-8, *café* has four letters and five bytes. Numerals, contraction tokens and punctuation inside retained forms can also change the result. The statistics file gives two decimal places.

Pybiber 0.3.1 averages the character lengths of tokens whose lowercased forms consist entirely of ASCII letters. For *B2B — café, 2024.* it returns zero when those are the supplied token forms. The catalogue target is three letters per orthographic word. [@pybiber]

MFTE 1.6.0.2 reports AWL over the whole tagged document. It counts Unicode code points in the retained spelling, including any digits or hyphens within a retained form. AFX and NFP are excluded from AWL. For the supplied fields `ex_AFX minister_NN`, both tokens count towards TTR, while MINISTER alone supplies the mean length of eight characters [@mfte].
