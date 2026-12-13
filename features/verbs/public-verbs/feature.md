---
tags: [verb, biber-1988]
unit: finite public verb
---
# Public verbs

Present- and past-tense verbs that express a public statement or other observable act of communication, including written reports and replies.

## Conventions

- Mark the verb of communication. Direct speech, a THAT-clause and a noun phrase are all possible complements. A reply can also stand alone.
- Count each tensed verb separately. In *she [said] little but [wrote] often*, both verbs count. In *she has written*, WRITTEN is a participle.
- The sense matters. A witness who *admits an error* makes an acknowledgment. A ticket that *admits two adults* describes entitlement to entry.
- A public statement can also call for action. In *they [insist] that the council repair the bridge*, mark INSIST here and in [suasive verbs](../suasive-verbs/feature.md). Evidence pointing to a conclusion, as in *the figures suggest a leak*, involves no act of communication.

## Notes

Feature 55 in section M of [@biber_1988, p. 242]. Biber gives 22 examples of public verbs. The rule uses those published lemmas, so it can miss other reporting verbs such as ANNOUNCE. It also matches ADMIT in the ticket example. AGREE, INSIST and SUGGEST occur in both the public and suasive lists.

CLEF’s contextual rule adds [nine reporting verbs](../../../lexicons/clef/additional-public-verbs.txt) to Biber’s examples. It checks for a statement even when THAT is omitted. In *the guard admitted two visitors*, ADMITTED describes entry. In *the guard admitted two visitors were missing*, WERE makes *two visitors* the subject of the reported clause. The rule also uses [subjects such as accounts and figures](../../../lexicons/clef/evidence-subjects.txt) to recognise agreement between records and inferences from evidence. A nearby noun can be misleading, especially when a subject has several modifiers.

MAT 1.3.2 gives PUBV its own output column. In *the guard announced that the gate was open*, ANNOUNCED is in MAT’s public list. In *we have written to both neighbours*, the participle WRITTEN also receives PUBV. A noun-tagged REPORT in *the courier folded the report* is excluded. [@mat]

Pybiber reports public verbs in `f_55_verb_public`. It counts SAY in *did the clerk say anything?* because SAY has a verb tag, even though DID carries the tense. INSIST can count as both public and suasive. [@pybiber]

Public verbs are unsupported as a separate MFTE 1.6.0.2 count. In extended mode, the communication category `COMM` includes SAYS in *Jo says the lock is broken* and the suasive verb RECOMMEND in *the nurses recommend a second test*. It omits HINT, one of Biber’s examples of a public verb. [@mfte]
