---
tags: [pronoun, third-person, biber-1988]
unit: pronoun form
---
# Pronoun it

The pronoun *it*, whether it refers to an entity or situation or serves a grammatical function without a referent, as in *it is raining*.

## Conventions

- Subject and object uses count: *it fell*, *I found it*.
- References to people, animals, things and whole situations count.
- Dummy uses count, including weather and time expressions, anticipatory *it* in *it is useful to practise*, and cleft *it* in *it was Lee who called*.
- Contracted forms count once. Mark only the pronoun part: *[It]'s*, *[It]’ll*.
- Possessive *its* and reflexive *itself* are outside this feature's scope.
- Abbreviations and mentions of word forms do not count: *IT support*, *it* named as a word.

## Notes

Feature 9 in [@biber_1988, pp. 225–226]. CLEF treats this as the form *it*, rather than the whole *it* paradigm.

The entry gives no token-level algorithm. The biber rule reconstructs it through case-insensitive form matching, with common auxiliary contractions handled as in the C1 rules. It does not distinguish pronouns from abbreviations or mentions of the word form.

MAT's PIT category covers *it*, *its* and *itself*. The MAT rule preserves that broader inventory even though the latter two are outside CLEF's conventions. Its case-insensitive word-boundary matching does not distinguish pronouns from abbreviations or word mentions; split contractions count, but fused forms are not expanded here.

Pybiber also includes *it*, *its* and *itself*, but requires a PRP-prefixed tag. This normally rejects the abbreviation *IT* while preserving the broader inventory's disagreement with CLEF's IT-only convention. Its word-boundary search and split-token behaviour are reconstructed; fused contractions are not expanded [@pybiber].

MFTE's PIT category also includes *its* and *itself*. Its main IT test accepts *it* and *It* without a grammatical tag restriction, but uppercase *IT* needs a P-prefixed tag and mixed-case *iT* is absent. A later case-sensitive correction lacks a starting word boundary and can tag words such as *hit* or *benefits* as PIT when supplied as PRP. The reconstruction preserves that source quirk and documents the remaining retagging and field-matching limits [@mfte].

The contextual rule requires a pronoun tag for separate IT and includes common fused auxiliary contractions. It counts dummy and referential uses without a dependency-role restriction. A narrow quoted-mention exclusion distinguishes *the word "it"* from ordinary direct speech. Nominal IT is normally rejected, but misleading tags, other mentions and unsupported tokenizations remain limitations.
