---
tags: [voice, biber-1988]
unit: passive predication
subsumed_by: [passives]
---
# By-passives

Passive predications formed with BE or GET in which a by-phrase expresses the participant corresponding to the subject of the active construction, as in *the parcel was delivered by a courier*.

## Conventions

- Include finite and non-finite BE and GET passives, contractions, perfects and progressives, following the broader passive feature.
- Include non-human agents and causes as well as human agents: *the house was destroyed by fire* counts.
- Include agentive by-phrases separated from the participle by other material or placed before the clause, including *by whom was it written?*.
- Exclude temporal, spatial, instrumental and manner uses of *by* when they do not express the corresponding active subject. Those passives remain agentless unless another by-phrase supplies an agent.
- Count each coordinated passive predicate separately. A shared agentive by-phrase can apply to more than one predicate.
- Exclude active clauses, HAVE/GET causatives, adjectival and ordinary copular uses, and reduced participle clauses or modifiers without BE or GET. Mark unresolved verbal/adjectival readings as unresolved.
- Mark the passive BE or GET and its passive participle. Leave the by-phrase, subjects, adverbs, complements and earlier auxiliaries outside the marked pieces; in *has been being watched*, mark only *being watched*.
- With a shared auxiliary, mark it with the first passive participle and mark subsequent passive participles as separate occurrences.

## Notes

Feature 18 in section F of [@biber_1988, p. 228]. It classifies passive predications by the presence of an agentive by-phrase. The definition includes both BE and GET passives, so its declared broader feature is passives.

The contextual rules take the same passive participles as their agentless counterparts and keep the ones for which those rules found an agentive *by*-phrase. Both parsers can identify an attached agent across intervening words or in fronted *by whom*. Non-human causes qualify, as in *the house was destroyed by fire*. A deadline in *the report was filed by Friday* gives no by-passive, even when the parser labels *by* as an agent.

In *the parcels got sorted and packed by the volunteers*, the trailing phrase supplies the agent for both participles. In *the parcel was sorted and was inspected by the clerk*, the rule assigns the phrase only to *inspected*. The sharing test covers a simple pair joined by *and* or *or*. More complex coordinations, ambiguous phrase meanings and parser attachment errors can change the result.

The Biber rule adds an immediately following *by* to each of the two printed BE patterns. The anchor remains the participle; the by-phrase provides classification context. Its notes describe the mapping to supplied Penn tags and the treatment of bare *be*.

The detector does not analyse the role of *by* or require its complement. It can count *was delivered by noon* and miss *was delivered yesterday by a courier*. GET passives, some questions and coordinated predicates without a repeated BE also fall outside its patterns. The original tagging and manual correction of participle functions [@biber_1988, pp. 216–217] are not reproduced.

MAT's BYPA reconstruction anchors on BE and tests for BY immediately after its VBD/VBN-prefixed token. It also permits a split negator before a one-token subject and accepts contracted *'s* without resolving IS versus HAS. Like its PASS counterpart, it accounts for early lexical retagging and documents remaining contextual and combined-string limitations. Its BY test does not establish that the phrase expresses an agent. The reconstruction applies MAT's conditional TO correction before testing any intervening or past-form slot.

Pybiber anchors on a token labelled `auxpass` and requires lowercase *by* two or three token positions later. It can therefore recognize GET passives and a one-token gap between the participle and BY, but does not check the intervening tokens, dependency attachment or agentive meaning. Longer gaps, fronted agents and uppercase BY are missed. Its original document-wide lookahead is reconstructed within each supplied sentence; the rule notes document that boundary difference separately from the source's positional heuristic.

MFTE 1.6.0.2 has no separate by-passive count. For example, it tags *arrested* as `PGET` in both *he got arrested yesterday* and *he got arrested by the police*. A BE passive with an expressed agent receives the same `PASS` tag as its agentless counterpart. By-passives are therefore unsupported for MFTE [@mfte].
