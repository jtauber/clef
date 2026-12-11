---
tags: [discourse, stance, biber-1988]
unit: hedging expression
---
# Hedges

A word or phrase that presents a value, description or proposition as approximate or uncertain, as in *something like twenty* or *it kind of works*.

## Conventions

- Mark one occurrence for the complete expression, including all three words of MORE OR LESS.
- Distinguish qualifying KIND OF or SORT OF from a noun naming a type, such as *a kind of berry*.
- ALMOST may also lower degree. Its membership in the downtoner feature does not cancel its hedge count.

## Notes

Feature 47 gives two single forms, three fixed phrases and two phrases with a preceding-word condition [@biber_1988, p. 240]. The rule can miss a genuine hedge at the start of a sentence because the KIND OF and SORT OF formulas require a preceding word.

MAT counts HDG on MAYBE, on the first word of AT ABOUT, SOMETHING LIKE and MORE OR LESS, and on OF in a qualifying KIND OF or SORT OF. The annotation covers the whole hedge in each case. In *no kind of*, MAT can first retag NO as synthetic negation, allowing a hedge count even though KIND names a type. ALMOST goes to the downtoner count [@mat].

Pybiber counts both *kind of works* and *what kind of berry*. It includes MAYBE and omits ALMOST, which it counts as a downtoner [@pybiber].

MFTE’s `HDG` can be a primary or an additional tag. It marks OF in *kind of works*, LIKE in *something like ten pounds* and LESS in *more or less*. In *at about six*, two source patterns mark ABOUT. MFTE’s raw count includes both tags, while CLEF records one occurrence at that anchor. SOMEWHAT finishes as a downtoner. [@mfte]
