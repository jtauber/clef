---
tags: [noun, nominalization, biber-1988]
unit: nominalization word
---
# Nominalizations

Nouns formed from verbs or adjectives with a nominalizing suffix to name an action, process, state or property, such as *destruction*, *movement* and *kindness*.

## Conventions

- Count each nominalization word once, including plural forms.
- Include nominalizations with suffixes outside Biber's four families, such as *arrival* and *refusal*. These are part of the feature but fall outside his detector.
- Treat nominal activity and event uses of participle forms under gerunds. Lexical *-ing* nouns naming objects or results, such as *a building*, belong to other nouns.
- Exclude nouns formed without a nominalizing suffix, such as *a reply* and *an exchange*. This catalogue treats them as other nouns.
- A matching ending alone does not establish a nominalization: *cement*, *moment* and *city* are not included merely because their spelling fits the rule.
- Exclude verbal uses, proper names and mentions of word forms. Mark only the nominalization word, leaving determiners, modifiers and complements outside it.

## Notes

Feature 14 in section E of [@biber_1988, p. 227]. The printed rule counts words ending in *-tion*, *-ment*, *-ness* and *-ity*, including their plural forms. It does not require a noun tag. The Biber rule preserves this form-based test, with case-insensitive matching and plural endings *-tions*, *-ments*, *-nesses* and *-ities*.

The linguistic definition is broader than that suffix inventory. Conversely, the rule can count unrelated words, verbs and proper names with the same endings. It operates on supplied tokens, so tokenization can affect compounds and possessives. These limitations belong to the detection method; the examples retain the linguistic distinctions.

The contextual rule uses common-noun tags and lemmas from either parser. It includes *decisions* and *attention*, excludes lookalikes such as *cement*, and uses a selective list for endings that also occur in many ordinary nouns. For example, it counts *arrival* and *refusal* but leaves *hospital* to other nouns. A label such as *the word* before a quoted token identifies a mention. On the saved spaCy analyses, *Felicity arrived* gives a false positive because *Felicity* is tagged as a common noun. In *KINDNESS matters*, the proper-noun tag on *KINDNESS* causes a miss.

The MAT reconstruction uses the same suffix families but requires a supplied tag beginning NN, including proper-noun tags. It also preserves the earlier removal of *addition* in *in addition*. Unlike the Biber rule, it excludes verbal *mention* when tagged VB; it still counts noun-tagged *cement*, *city* and *Felicity*. Its note separates these source behaviours from the limits of reconstructing MAT's processing of supplied tokens [@mat].

The pybiber reconstruction requires UPOS NOUN, excluding proper nouns, and applies its own list of 57 excluded forms after the suffix test. The list removes some suffix false positives, such as *city*, *moment* and *apartment*, but also genuine nominalizations such as *attention*. It does not remove *cement*. These are source decisions, preserved independently of the feature's linguistic annotations. The rule uses supplied tokens and documents the limits of approximating pybiber's lowercasing with case-insensitive matching [@pybiber].

In MFTE’s extended mode, a noun must have a qualifying suffix and a run of at least five letters to receive NOMZ. Proper nouns, compound heads and nouns already assigned a semantic class have an additional tag that prevents the match. In *different illnesses require different treatments*, only *illnesses* receives NOMZ because MFTE lists *treatments* as an abstract-process noun. The rule also preserves suffix false positives such as *cement* [@mfte].
