---
tags: [verb, biber-1988]
unit: finite private verb
---
# Private verbs

Present- and past-tense verbs that express a mental state, an act of cognition or a perception through which someone gains knowledge.

## Conventions

- Mark the verb itself, whether it takes a clause (*I [think] she left*), a noun phrase (*I [remember] her name*) or no expressed complement (*I [forgot]*).
- Count the finite lexical verb. In *she [knew]*, KNEW bears tense. In *she has known*, tense is on HAS.
- Distinguish an experiencer's perception in *I felt the floor shake* from a description of a surface in *the cloth felt rough*.

## Notes

Feature 56 in section M of [@biber_1988, p. 242]. Biber prints 35 examples of private verbs. The rule tests these lemmas and their tense tags. It can miss SUSPECT in a statement of belief and count FEEL in a description of cloth. DECIDE also appears in Biber’s suasive list.

MAT 1.3.2 reports PRIV separately. Its list includes SUSPECT and the participle KNOWN. The source repeats PRETEND and omits PRETENDS, so *I pretend* can count where *she pretends* does not. A verb-tagged DECIDED receives both PRIV and SUAV. [@mat]

Pybiber’s `f_56_verb_private` has the same gap for PRETENDS. It also counts nonfinite forms such as THINKING in *he is thinking about the missing page*. [@pybiber]

Private verbs are unsupported as a separate MFTE 1.6.0.2 count. Extended mode assigns `MENTAL` to THINK in *I think the hinge is loose*. Biber also lists MEAN as a private verb, but MFTE assigns it to `COMM` in *they mean well*. [@mfte]
