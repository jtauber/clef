---
tags: [verb, biber-1988]
unit: finite suasive verb
---
# Suasive verbs

Present- and past-tense verbs that express an intention to bring about an action or change, as in a request, recommendation, command or proposal.

## Conventions

- Mark the verb expressing the intended change. A desired action can be conveyed by a clause, an infinitive or a noun phrase, as in *they [requested] a recount*.
- A claim about what already happened can use the same verb as a demand for action. In *I insist that the figures were accurate*, INSIST affirms a claim. In *they insist that the council repair the bridge*, it calls for a repair.
- Count the lexical verb when it bears present or past tense. In *the panel has recommended a recount*, RECOMMENDED is a participle.
- Count *she [asked] for a recount* and *she [asked] the driver to stop*. A question seeking information, such as *she asked where the station was*, falls outside this convention. In *we [decided] to close the gate*, the decision expresses both a mental act and an intention to act.

## Notes

Feature 57 in section M of [@biber_1988, p. 242]. Biber prints 19 examples of suasive verbs. The reconstruction matches these lemmas without inspecting their complements or distinguishing their senses. It therefore finds both uses of INSIST above. It misses REQUIRE in *the judge required both parties to attend* because that lemma is absent from the printed examples. AGREE, INSIST and SUGGEST also occur in the public list, and DECIDE in the private list.

CLEF’s contextual rule adds [five verbs](../../../lexicons/clef/additional-suasive-verbs.txt) to the published examples. For verbs with several readings it looks for evidence of the action, such as *to close the gate*, *on a recount* or *that he should apologise*. In *we recommend that the driver request a receipt*, RECOMMEND carries tense. The bare form REQUEST supports the reading of RECOMMEND as a proposal. REQUEST itself is subjunctive and receives no mark. With a plural subject a present-tense assertion and a proposal can have identical wording.

MAT 1.3.2 reports SUAV separately. A listed verb qualifies in a finite clause, after a modal, or as a participle. For instance, *the panel has recommended a recount* gives one SUAV on RECOMMENDED. MAT gives INSIST both SUAV and PUBV whether the speaker affirms a fact or demands action. [@mat]

Pybiber counts suasive verbs in `f_57_verb_suasive`. In *I decided that my first estimate was wrong*, DECIDED contributes to both the suasive and private counts, even though the speaker is reporting a conclusion. [@pybiber]

Suasive verbs are unsupported as a separate MFTE 1.6.0.2 count. Extended mode assigns `COMM` to RECOMMEND in *the nurses recommend a second test* and `CAUSE` to REQUIRED in *the judge required both parties to attend*. In *they requested a recount*, REQUESTED receives neither tag. [@mfte]
