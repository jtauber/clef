---
tags: [discourse, stance, biber-1988]
unit: hedging expression
---
# Hedges

A word or phrase that presents a value, description or proposition as approximate or uncertain, as in *something like twenty* or *it kind of works*.

## Conventions

- Mark one occurrence for the complete expression, including all three words of MORE OR LESS.
- Count KIND OF and SORT OF when they soften a description or claim. KIND names a type in *a kind of berry* and describes someone’s generosity in *it was kind of you to help*.
- Count SOMETHING LIKE when it gives an estimate or introduces approximate wording. In *they found something like a coin*, SOMETHING refers to the object they found.
- Count MORE OR LESS when it means *approximately*. In *do you want more or less sugar?*, the speaker offers two alternatives.
- Distinguish MAYBE expressing uncertainty from a noun naming a reply, as in *a definite maybe*.
- ALMOST may also lower degree. Its membership in the downtoner feature does not cancel its hedge count.

## Notes

CLEF’s contextual rule uses the same seven expressions as Biber. It allows a hedge at the start of a sentence or after punctuation. In *that kind of surprised me*, the verb after OF helps identify THAT as the subject. In *that kind of thing happens*, THAT is a determiner. Stanza and spaCy can both tag WORKS as a plural noun in *this kind of works*. The rule shares a [list of possible verb readings](../../../lexicons/clef/singular-verb-readings.txt) with the contextual demonstrative-pronoun rules.

For SOMETHING LIKE, the rule looks for a number, a time expression, a quantity such as *an hour* or the start of a quotation. The [list of units and quantities](../../../lexicons/clef/approximation-units.txt) covers common examples after A or AN. Unlisted measures can be missed. For MORE OR LESS, a following noun or a nearby THAN suggests a choice between alternatives. Without those cues, *do you exercise more or less?* can be mistaken for an approximation.

Biber lists two single forms, three fixed phrases and two phrases with a preceding-word condition for feature 47 [@biber_1988, p. 240]. The rule can miss a genuine hedge at the start of a sentence because the KIND OF and SORT OF formulas require a preceding word.

MAT counts HDG on MAYBE, on the first word of AT ABOUT, SOMETHING LIKE and MORE OR LESS, and on OF in a qualifying KIND OF or SORT OF. The annotation covers the whole hedge in each case. In *no kind of*, MAT can first retag NO as synthetic negation, allowing a hedge count even though KIND names a type. ALMOST goes to the downtoner count [@mat].

Pybiber counts both *kind of works* and *what kind of berry*. It includes MAYBE and omits ALMOST, which it counts as a downtoner [@pybiber].

MFTE’s `HDG` can be a primary or an additional tag. It marks OF in *kind of works*, LIKE in *something like ten pounds* and LESS in *more or less*. In *at about six*, two source patterns mark ABOUT. CLEF reproduces both tags in the MFTE raw count. Gold scoring uses the single position. SOMEWHAT finishes as a downtoner. [@mfte]

In *no sort of claim* and *no kind of warning*, MFTE changes the determiner tag on NO to the negation tag `XX0`. When MFTE reaches OF, the usual determiner exclusion no longer applies, so it adds `HDG` to OF. The catalogue treats both phrases as categorical denials. In *the sort of claim* and *the kind of warning*, THE retains its determiner tag and blocks the MFTE count.

In *he sort of acted surprised* and *she sort of acted surprised*, SORT OF softens the description in both sentences. MFTE’s filled-pause pattern also matches HE, so HE temporarily loses its pronoun tag and allows a hedge on OF. SHE keeps its pronoun tag and blocks the hedge. The same contrast applies to *kind of* when KIND has a noun tag.
