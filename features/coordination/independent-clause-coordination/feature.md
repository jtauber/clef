---
tags: [coordination, clause, biber-1988]
unit: independent clause coordinator
---
# Independent clause coordination

An occurrence of *and* introducing a further independent clause, as in *the pilot waved and the passengers cheered*.

## Conventions

- Mark only AND. Count each link once, including a link to a preceding sentence.
- Include statements and questions. A clause can begin with an adverbial before its subject, as in *and when the rain stopped, we left*.
- Exclude coordinated predicates sharing a subject and coordination within a phrase. In *the pilot waved and smiled*, SMILED shares the subject of WAVED.
- Exclude AND joining two subordinate clauses. Other coordinators such as OR and BUT fall outside this feature.

## Notes

Feature 65 in section O of [@biber_1988, pp. 75, 245]. Biber gives three tests for clause-initial AND. One combines a preceding comma or tone-unit boundary with a restricted set of following words. A second requires preceding clause punctuation. A third uses the expression following AND alone.

In *the pilot waved, and she smiled*, the comma and SHE satisfy the first test. Removing the comma leaves the two independent clauses intact, but the written text supplies no boundary there. Conversely, the WH-word in *I wonder who called and who answered* satisfies the third test even though both questions are embedded.

MAT counts AND as ANDC after a punctuation tag, including a comma [@mat]. In *the guests had tea, coffee, and biscuits*, the comma alone is enough. The catalogue treats this AND as phrasal. Without punctuation, MAT also accepts certain following words and tags. In *the pump failed and as a result the cellar flooded*, the earlier conjunct rule has marked AS in AS A RESULT.

In *the bell rang. And the doors opened*, MAT can see the full stop before AND when it processes the whole text. When the second sentence is supplied alone, MAT’s previous-token lookup reads its final full stop instead. CLEF evaluates each sentence separately, so neither full stop serves as a preceding token.

Pybiber’s `f_65_clausal_coordination` looks for a subject labelled `nsubj` within three tokens after a coordinator tagged `CC` [@pybiber]. It excludes coordinators labelled `ROOT`. In *the pilot waved and she smiled*, SHE qualifies even without a comma. In *I wonder who called and who answered*, the second WHO also qualifies, though the two questions are embedded. The test also accepts BUT in *I called, but nobody answered*.

MFTE’s optional constituency pass counts `CCCls` when a coordinator joins two constituents labelled `S` [@mfte]. The test can count embedded clauses. In *we waited until the bell rang and the doors opened*, both clauses fall under UNTIL. Conversely, in *will you wait here, or shall I come back later?*, the two questions have the label `SQ` and fail the test. The spelling of OR plays no part.

MFTE allows a comma before AND in *the pilot waved, and she smiled*. In *Jo smiled and, after a pause, Kim laughed*, the comma after AND interrupts MFTE’s search for AND followed immediately by the words of the second clause.
