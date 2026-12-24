---
tags: [aspect, biber-1988]
unit: perfect verb phrase
---
# Perfect aspect

Verb phrases in the perfect: a form of the auxiliary *have* followed by a past participle, as in *she has left*, *they had been warned* or *to have known*.

## Conventions

- Each perfect counts once, however many words come between the auxiliary and the participle: *has she really left* is one.
- Count each coordinated perfect predicate separately, even when HAVE is shared: *has left and returned* contains two occurrences. Mark shared HAVE with the first participle and each later coordinated participle separately.
- Every form of *have* counts: present (*has left*), past (*had left*) and non-finite (*having left*, *to have left*, *should have left*).
- Contracted *'ve*, *'d* and *'s* count when they are HAVE: *they'd left*, *it's been raining*, but not *the window's broken*.
- Perfect progressives and perfect passives count once: *has been working*, *had been told*.
- *have got* expressing possession or obligation (*I've got a car*, *she's got to go*) does not count. *have gotten*, and *have got* in other senses (*he's got much better*), count.
- *have* with an object and a participle (*she had her car repaired*, *we had it fixed*) is not a perfect.
- An auxiliary whose participle is left out (*Have you finished? Yes, I have.*) does not count.
- In examples, brackets mark HAVE and the participles in its verb sequence, as in *[has been working]*. Subjects, adverbs and non-verbal complements are left outside the brackets. Separate pieces of one occurrence share a subscript label.

## Notes

[@biber_1988, p. 223] gives two patterns: HAVE, then up to two optional adverbs, then a past participle; and, for questions, HAVE, a noun or pronoun, then a past participle. His HAVE includes *'ve* and *'d* but not *'s*, and his past participle category includes any past tense form (p. 222). The biber rule reconstructs these patterns. Its second pattern also matches *have* with an object and a participle (*had it fixed*), and so do MAT's and MFTE's.

Biber's tagger marked the perfect on the past participle, as in his sample output (Table II.1, p. 218): in *had been warned* the perfect is on *been* and the passive on *warned*. MFTE also tags the participle, while MAT and pybiber count the auxiliary. The examples allow a detection to be anchored on HAVE or any participle in the same verb sequence. A detection's anchor must overlap a marked piece of the occurrence; its surrounding span does not determine whether it receives credit.

The default `ud` rule also anchors on HAVE. It follows the dependency links to check the predicate and its auxiliaries or copula. In *has been there* and *have you been on a student exchange*, UD makes *there* and *exchange* the heads. The rule uses those heads to find the construction but reports *has* or *Have*, so the non-verbal complements stay outside the brackets.

Anchoring on HAVE gives the default only one detection in *she has left and returned*. The `contextual` rule anchors on participles and can count both *left* and *returned*. Its word order patterns can also mistake a causative for a perfect, as in *we had it repaired*. The dependency check keeps that example out of the default count.

The contextual past-tense and BE-passive rules reuse `perfect-aspect/contextual`. Its patterns draw on MFTE without reproducing temporary retagging. Reuse does not change the perfect feature's definition or exempt the rule from these examples.

The perfect counts in both *she has had to leave* and *she has had to*. In the first, MFTE replaces the perfect tag on *had* with a necessity-modal tag. In the second, the full stop makes MFTE retag TO as IN first, so *had* keeps its perfect tag.

In *whoever it was had meant to help*, the subject ends at *was* and the perfect begins at *had*. MFTE checks for passives first. If a parser tags *had* as a past participle (VBN), MFTE treats *was had* as a passive. The resulting PASS tag prevents *had* from acting as the auxiliary of *meant*. A past-tense tag (VBD) on *had* lets MFTE detect the perfect.

In *he's had enough*, *'s* stands for HAS and *had* is the participle. MFTE initially treats *'s had* as a passive too, but its perfect test restores *had* to PEAS after *'s*. The same correction works across the adverb in *he's already had enough*.

In *have you checked the figures?*, MFTE allows a single pronoun between HAVE and the participle. Adding *actually* changes which tags it accepts on the first intervening word. The pronoun now blocks detection. In *they had not all disappeared*, MFTE has already tagged *not* as a negator, which qualifies in the first position. It ignores the tag on *all*. The past-tense reconstruction reuses this rule to exclude the participle.

In *I have most enjoyed the music*, *most* modifies the participle. In *we submitted ten proposals, only to have most rejected by the board*, *most* is the object of *have* and stands for most of the proposals. Only the first sentence contains a perfect. MFTE treats *most* as an emphatic before a VBN in both sentences, even when the input tags it as a superlative adjective. The reconstruction preserves both counts.

Both *it has thus been useful* and *it has thus far been useful* contain a perfect. MFTE changes *thus* to a causal connector before checking for perfects, except before *far*. With two words between HAVE and the participle, the adverb tag on *thus* in *thus far* suffices. The reconstruction preserves the resulting difference in counts.

In *the militia had likewise fled*, MFTE replaces the adverb tag on *likewise* with ELAB before testing for a perfect. It leaves *fled* uncounted. In *the militia had already fled*, MFTE still sees an adverb between HAD and FLED and counts the perfect. Both sentences contain a past perfect.
