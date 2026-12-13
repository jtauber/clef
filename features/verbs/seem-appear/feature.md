---
tags: [verb, biber-1988]
unit: finite form of SEEM or APPEAR
---
# SEEM and APPEAR

Present- and past-tense forms of the verbs SEEM and APPEAR.

## Conventions

- Mark the verb itself in an adjectival predicate, a clause with introductory IT or a construction with an infinitive, as in *it [seems] likely*, *it [appears] that she left* and *the lock [seems] to work*.
- Count APPEAR also when someone comes into view or makes an appearance. The feature is the named pair of verbs, and an individual occurrence need not express uncertainty.
- The lexical verb must bear tense. Compare *the moon [appeared]* with *the moon has appeared* and *the moon might appear*.
- Exclude the subjunctive in *they insist that the witness appear in person*. Include the past tense in *they insist that the witness [appeared] in person*.

## Notes

Feature 58 in section M of [@biber_1988, p. 242]. Biber discusses the evidential use of the two verbs and names both lemmas explicitly. The rule counts either lemma with a present- or past-tense tag.

CLEF’s contextual rule starts with the same two lemmas and tense tags. Both parsers give APPEAR the present-tense tag VBP in *the judge ordered that he appear in person*. The combination of a directive and a singular subject favours a subjunctive here. The rule allows THAT to be omitted. It also checks for auxiliaries, infinitival TO and quoted mentions of the word. With a plural subject, as in *they insist that the witnesses appear*, the form alone leaves the reading open.

MAT 1.3.2 gives SEEM and APPEAR one joint column, SMP. It counts verb-tagged forms of either verb, including APPEARED in *the moon has appeared* and APPEARING in *the band is appearing*. Both literal and evidential uses qualify. [@mat]

Pybiber’s `f_58_verb_seem` includes both SEEM and APPEAR. In *two dots appeared on the screen and seemed to merge*, the column records two occurrences. It also counts APPEAR after MIGHT. [@pybiber]

SEEM and APPEAR are unsupported as a separate MFTE 1.6.0.2 count. In *this key seems to fit*, extended mode counts two verbs under `EXIST`, SEEMS and FIT. The `ToVPROB` tag on TO counts an infinitival complement. It also occurs after HAPPEN and TEND, and there is no such complement in *the moon appeared above the ridge*. [@mfte]
