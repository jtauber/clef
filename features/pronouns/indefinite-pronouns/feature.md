---
tags: [pronoun, indefinite, biber-1988]
unit: indefinite-pronoun expression
---
# Indefinite pronouns

Pronouns that express an indefinite person, thing or quantity without an accompanying noun, as in *someone called*, *nothing changed* or *some stayed*.

## Conventions

- Compound forms in *-body*, *-one* and *-thing* count when used as pronouns, including *no one* and *no-one*.
- Independent quantifiers count: *none arrived*, *some stayed*, *both agreed*. Determiners accompanying a noun do not: *some people*, *both books*.
- Generic *one* counts: *one should be careful*. Numerals in *one book* and noun substitution in *the red one* are outside this feature's scope.
- Possessive and contracted forms count once. Mark the pronoun part: *[someone]'s bag*, *[Nobody]'s waiting*.
- Mark *no one* or *no-one* as one occurrence, including both parts.
- Locative adverbs such as *nowhere* and *somewhere* do not count.
- Noun uses and mentions of word forms do not count: *a nobody*, *nothing* named as a word.

## Notes

Feature 11 in [@biber_1988, p. 226]. The printed list is stored in `lexicons/biber_1988/indefinite-pronouns.txt`. Its entry *nowhere* is preserved there even though locative uses are outside CLEF's conventions for this feature.

The contextual rules combine compounds in -BODY/-ONE/-THING with an explicit inventory of independent quantifiers and a pronoun-tag test for generic ONE. Nominal-head dependency roles separate these uses from determiners and degree modifiers; a determiner on a compound excludes lexical nouns such as *a nobody*. NO ONE and split NO-ONE anchor on ONE and count once. Separate UD and spaCy variants accommodate their role labels, including possessives and one-edge coordination. Incorrect coordination or determiner parses can cause misses. The rules do not resolve every nominal sense or word mention, and unlisted indefinite expressions remain outside their coverage.

The biber rule uses the listed forms without a POS test. It misses *no one* and unlisted independent quantifiers, and can count noun uses and mentions. It also misses possessives and contractions when they are kept as one token with the pronoun.

MAT initially retags the same thirteen forms as INPR, but then moves nine to QUPR and *nowhere* to PLACE. Its reported INPR category therefore ordinarily retains only *nobody*, *none* and *nothing*. The MAT reconstruction preserves this sequence of exclusions. The original and later quantifier-pronoun inventories are stored separately under `lexicons/mat/`; QUPR is not silently added back into INPR.

Pybiber retains all thirteen forms in its regex inventory, including *nowhere*, without requiring a pronoun tag. It does not apply MAT's later QUPR and PLACE exclusions. It therefore shares the lexical inventory's misses and overcounts, including locative *nowhere* and nominal *nobody*. The source list is recorded in `lexicons/pybiber/indefinite-pronouns.txt`; the rule documents word boundaries, underscore suffixes and punctuation replacement [@pybiber].

MFTE's related QUPR category uses the fifteen forms in `lexicons/mfte/quantifier-references.txt`, including *noone*, *no-one* and *others*, and excludes *nowhere*. It also counts *no one*, *each other* and *one another* on their second token. The two reciprocal expressions broaden the source category beyond indefinite pronouns. The multi-token conditions ignore case only on the first token; the reconstruction preserves that asymmetry. Independent *any*, *some*, *both* and generic *one* are not added, despite a source comment claiming that ANY was added. The rule follows the implemented category and documents its differences from CLEF's conventions [@mfte].
