---
tags: [lexical-specificity, biber-1988]
unit: percent
result: scalar
---
# Type/token ratio

The number of distinct word forms in a sample divided by the number of word tokens, expressed as a percentage. CLEF uses the moving-average type/token ratio over 400-word windows (MATTR-400).

## Conventions

- Use the orthographic words defined in [FORMAT.md](../../../FORMAT.md#text-measures). Count *Read* and *read* as one type, and *read* and *reads* as two.
- Begin with words 1–400, then take words 2–401, 3–402 and so on through the last complete window. Windows can cross sentence boundaries. Start afresh for each text.
- Within each window, count each distinct form once. All 400 words contribute to the denominator, including function words and repetitions.
- Average the window percentages without rounding them. A text with exactly 400 words has one window. A shorter text has no value (`null`).

## Notes

Feature 43 in section J of [@biber_1988, pp. 238–239]. Biber divides the number of types in the 400-word sample by four to obtain a percentage. For example, 100 distinct forms give 25%. He also describes a preliminary calculation over the entire text. The published analysis uses the fixed sample so the result is comparable across texts of different lengths. Section J leaves word boundaries and type identity underspecified. CLEF supplies those conventions.

The `biber` rule uses only the first 400 words. The `contextual` rule keeps the sample size fixed while including vocabulary from later in the text. In the 401-word example, the first window has nine types (2.25%). The second loses one occurrence of *Wait* but retains others and gains *Tomorrow*, giving ten types (2.5%). The mean is 2.375%.

MAT 1.3.2 lets the analyst choose a window. The reconstruction uses 400 and reads MAT’s final tagged text [@mat; @nini_2019]. Its statistics file reports a type count. CLEF expresses it in percent using MAT’s own division by four before standardization. In *Cat cat.*, MAT retains two tokens with one real type. The missing positions supply a second, empty type, so the file reports 2 and the comparable value is 0.5%. The short-text convention above gives this catalogue example an expected value of `null`.

Pybiber 0.3.1 distinguishes READ tagged as a noun from READ tagged as a verb. Its default uses either the whole document or moving windows of 100 eligible tokens, depending on the shortest nonempty eligible document in the batch. The same long document can therefore receive different values in different batches. Its raw ratio is multiplied by 100 for comparison here. [@pybiber]

MFTE 1.6.0.2 reports TTR as a ratio. With its default window it uses the first 400 eligible tokens, or the whole text if fewer qualify. In *Go, go now!*, GO and NOW give two types across three tokens. MFTE writes `0.6667` to its CSV, which gives 66.67% on the catalogue scale [@mfte].
