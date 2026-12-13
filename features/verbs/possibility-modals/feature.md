---
tags: [verb, modality, biber-1988]
unit: possibility modal auxiliary
---
# Possibility modals

CAN, MAY, MIGHT and COULD as modal auxiliaries, including uses that express ability, permission or possibility.

## Conventions

- Mark the modal itself. In *she [can] sing and dance*, one modal governs two verbs. In *she [can] sing and [might] dance*, each modal counts.
- Include questions, elliptical answers and negatives. Mark the modal portion of a negative, as in *[can]not* and *[ca]n't*. In *[might]'ve*, the contracted HAVE belongs to the perfect.
- Exclude lexical and nominal uses of the same words, including CAN in *they can peaches*, the month MAY and the noun MIGHT. Expressions such as *be able to* fall outside this four-form class.

## Notes

Feature 52 in section L of [@biber_1988, p. 241]. Biber gives the four forms and includes contractions. The reconstruction matches word forms. In *May I leave in May?* it counts both instances of MAY. Only the first is a modal auxiliary.

CLEF’s contextual rule uses a modal or auxiliary tag for full forms and also recognises contractions by spelling. It counts only the first CAN in *Can you can the beans?* The second follows the subject and takes a noun phrase as its object. In *they can peaches*, Stanza tags PEACHES as a base verb but gives it the lemma PEACH. The rule treats the lost final *s* as evidence of a plural object. In *they can focus*, the lemma FOCUS retains the *s*. This distinction depends on the supplied lemma and cannot resolve every ambiguity, such as *they can fish*.

MAT counts both instances of MAY in *May I leave in May?* It also accepts CA tagged MD, even without a following negative. An unsplit *cannot* falls outside its POMD pattern. [@mat]

Pybiber requires the Penn modal tag MD. In *May I leave in May?* it counts the question-initial MAY and skips the month tagged NNP. It still counts lexical CAN in *they can peaches every August* on the saved spaCy parse, which tags CAN as MD. [@pybiber]

In extended mode MFTE combines CAN (MDCA), COULD (MDCO) and MAY or MIGHT (MDMM) in MDPOSSCall. BE ABLE TO has its own tag, ABLE. In *the key might've fallen behind the desk*, Stanza tags MIGHT as MD and spaCy tags it as NN. MFTE counts it only on the Stanza input. [@mfte]
