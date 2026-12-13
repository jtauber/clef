---
tags: [adjective, biber-1988]
unit: adjective word
---
# Predicative adjectives

Adjectives that predicate a property of a subject or object, as *cold* does in *the tea is cold* and *flat* does in *they hammered the sheet flat*.

## Conventions

- Mark the adjective alone. Count coordinated adjectives separately and include comparative and superlative forms.
- Include subject complements after verbs such as *be*, *seem* and *become*, and adjectives predicated of objects.
- Include a participle form when it describes a property or state. Exclude verbal uses in progressives, perfects and passives.
- Exclude adjectives that modify a noun within its noun phrase.

## Notes

Feature 41 in section I2 of [@biber_1988, pp. 237–238]. Biber requires BE immediately before the adjective and tests what follows. The test can recognize *the tea is cold.* but miss *the tea seems cold* or *the tea is very cold*. The period is a following token in the first example. His hand review determined whether a participle form was adjectival [@biber_1988, pp. 216–217, 233]. The automatic candidate rule uses supplied Penn tags before that review.

The contextual rules count adjectives that describe a subject or object. In *they found the map useful*, UD attaches *useful* to *found* as an open complement. In spaCy’s analysis, *map* is the subject of *useful*. Both rules also recognize coordinated predicates such as *warm and dry*. Both parsers tag *still* as an adverb in *the water looked cold, clear and still*, which leaves the final adjective undetected.

MAT 1.3.2 allows negation and one intervening adverb after BE [@mat]. In *the room was warm and dry*, it marks WARM as PRED, retags AND as a phrasal coordinator, then extends PRED to DRY. Its negative lookahead also lets it count *quiet* at the end of *the room is quiet* without punctuation.

Pybiber counts an adjective immediately after a verb or auxiliary with one of twelve linking lemmas [@pybiber]. Its lookahead distinguishes *the room is quiet.* from unpunctuated *the room is quiet* at document end. The period allows QUIET to count. The missing next token in the second text prevents the count.

MFTE assigns JJPR to the adjectives left after its attributive passes. In *they are careful drivers*, main-verb ARE also causes CAREFUL to receive JJPR. [@mfte]

In *Most people agreed*, MOST has already become a quantifier (QUAN) by the time MFTE checks for adjectives. It contributes to neither adjective count. With the supplied tags MOST/JJS AGREED/VBD, the verb leaves the adjective tag in place and MFTE counts MOST as predicative. [@mfte]
