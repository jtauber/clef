---
tags: [verb, infinitive, subordination, biber-1988]
unit: infinitival construction
---
# Infinitives

TO-infinitival constructions, whether they complement verbs, nouns or adjectives or function as purpose clauses or clausal subjects.

## Conventions

- Count each infinitival clause once. Mark its TO and first verb; an intervening adverb may be left outside the marked pieces.
- In a perfect, passive or progressive infinitive, mark the first verb after TO, not later verbs in the auxiliary chain.
- Coordinated verbs sharing one TO within a clause count once; separately introduced infinitives count separately.
- Exclude bare infinitives, prepositional TO and ellipsis with no expressed infinitival verb.

## Notes

Feature 24 in section H1 of [@biber_1988, p. 232].

The CLEF contextual rule uses the same token pattern on both parsers. It anchors on the first base-form verb after infinitival TO and reuses the [split-infinitive rule](../split-infinitives/feature.md) for intervening adverbs, coordinated adverbs and negation. In *to never again be late*, BE supplies the anchor. Prepositional TO and an elided infinitive have no qualifying verb.

Biber's printed pattern is TO, optionally one adverb, then a base-form verb. It does not distinguish complements from purpose clauses. The rule anchors on the base-form verb, allowing the same occurrence convention for split and unsplit infinitives.

MAT 1.3.2 counts the infinitival marker itself whenever its TO tag survives. An elided verb or two intervening adverbs can therefore give one detection. [@mat]

Pybiber 0.3.1 counts *to* when its tag begins with `TO` [@pybiber]. In *I would like to, but I cannot*, spaCy tags *to* as `TO` and labels it `prep`. Pybiber counts it even though the verb is elided. In *we went to school*, spaCy tags *to* as `IN`, so pybiber excludes it. The only dependency label that affects this count is `punct`.

Infinitives are unsupported as a separate MFTE 1.6.0.2 count. The basic pass converts remaining `TO` tags to `IN`, and `SPLIT` combines split infinitives with split auxiliaries. Extended mode reports selected stance complements in `ToSTNCall`. *I want to leave* qualifies through WANT, while the subject infinitive in *to learn takes time* has no such governor. None of these columns gives the general TO-infinitive count. [@mfte]
