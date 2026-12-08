---
tags: [voice]
unit: passive predication
---
# Passives

Passive predications formed with BE or GET, where the subject corresponds to an object of the corresponding active verb.

## Conventions

- Include the occurrences defined by both the BE-passive and GET-passive features, with finite or non-finite auxiliaries, contractions, perfects and progressives.
- Count each coordinated passive predicate separately, including when an auxiliary is shared.
- Exclude adjectival and ordinary copular uses, HAVE/GET causatives and reduced participial modifiers without BE or GET. Mark unresolved verbal/adjectival readings as unresolved.
- Mark the passive BE or GET and its passive participle. Leave earlier perfect HAVE, subjects, adverbs and complements outside the marked pieces.
- With a shared auxiliary, mark it with the first coordinated participle and mark later passive participles as separate occurrences.
- Evaluate the broader passive feature independently; do not add its count to the counts of its subtypes as though they were separate occurrences.

## Notes

This feature supplies the shared broader category for BE passives and GET passives under CLEF's conventions. The `subsumed_by` declarations on those features describe their linguistic scope. The contextual rule separately chooses to combine their contextual detectors. It inherits their detection limitations, including causative and adjectival false positives and possible matches across clause boundaries. Subsumption itself does not require any particular detector or rule composition.

The `ud` and `spacy` rules provide the passive participle anchors used by the two section F contextual rules. They follow `aux:pass` or `auxpass` from the predicate to BE or GET, including across subjects, adverbs and other intervening words. A coordinated past participle can share the auxiliary on its head. An ordinary GET causative such as *she got the car repaired* lacks the passive auxiliary link. The existing `contextual` rule combines the separate BE and GET word-order rules and remains available for comparison.

MFTE 1.6.0.2 tags the participle of a BE passive as `PASS` and that of a GET passive as `PGET`. In extended output, `PASSall` groups the two tags. This is the MFTE category corresponding to the broader passive feature. It includes passives with and without an expressed agent [@mfte].
