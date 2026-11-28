---
tags: [adverbial, time, biber-1988]
unit: adverbial word
---
# Time adverbials

Single words used adverbially to express time, including when something happens, how long it lasts or how often it happens.

## Conventions

- Each adverbial word counts once. In examples, mark only that word: *very [soon]*. Adjacent adverbials count separately: *[early] [today]*.
- Temporal complements of *be* count: *the meeting is tomorrow*.
- Repetition and frequency uses count: *try again*, *I saw her once*.
- Adjectival and nominal uses do not count: *the early train*, *tomorrow is a holiday*.
- Words introducing temporal clauses do not count: *once* in *once you arrive, call me*.
- Uses that only organise discourse, without a temporal meaning, do not count.
- Multiword prepositional and noun phrases, such as *on Monday* and *all night*, are outside this feature's scope.
- A temporal word inside such a phrase is not counted separately: *yesterday* in *since yesterday*, or *today* and *tomorrow* in *until today or tomorrow*.
- The feature is not restricted to Biber's word list: temporal *already* and *then* count.

## Notes

This is feature 5 in section B of [@biber_1988, p. 224]. Biber supplies a list of 28 words, drawn from Quirk et al., and explains that he excludes items with other major functions, such as *last* and *next*. The list is stored in `lexicons/biber_1988/time-adverbials.txt`.

The contextual and contextual-spacy rules are CLEF proposals using UD v2 and spaCy dependencies respectively. They use Biber's list plus *already* and *then* as candidates. Adverbial dependency roles retain noun-tagged date words, temporal predicates, and repetition or frequency uses of *again* and *once*. The rules exclude nominal arguments, attributive modifiers and clause markers. They also recognize *early today* as two adverbial words when a parser labels *early* as an adjectival modifier of adverbial *today*. Prepositional and determined nominal phrases are excluded, with coordination followed through one dependency edge.

These contextual rules do not fully resolve temporal meaning. Discourse-only *now* and inferential *then* can have the same dependencies as temporal uses, and *soon* inside the clause marker *as soon as* can still be parsed as an ordinary adverb. These remain possible false positives. A comma alone does not justify excluding *now*: both temporal and discourse uses can be followed by one. Parsers can also attach a nominal object such as *yesterday* in *she described yesterday as a disaster* as a temporal modifier. Ambiguous nominal readings and unlisted time or frequency words remain further limits. The examples include these contrasts; the feature's definition is broader than the rules' lexical inventory.

The biber rule matches the listed forms without testing their function in context. It can therefore count non-adverbial or non-temporal uses and miss time adverbials absent from the list, including *already* and *then*.

MAT 1.3.2 [@mat] adds the spellings *to-day*, *to-morrow* and *to-night*. It excludes *soon* immediately before *as* and retags *now* after punctuation as a discourse particle. The mat rule includes these exclusions within a sentence; its note explains the source's additional behaviour at input and sentence boundaries. The word list is stored in `lexicons/mat/time-adverbials.txt`. Like Biber's rule, it does not require an adverb tag or otherwise distinguish temporal uses from nominal, adjectival or clause-introducing uses.

Pybiber 0.3.1 [@pybiber] uses 29 forms with an R-prefixed tag: Biber's list without *afterwards* or *soon*, plus *to-day*, *to-morrow* and *to-night*. Its inventory is stored in `lexicons/pybiber/time-adverbials.txt`. The pybiber rule preserves tag-prefix and word-boundary matching and excludes tokens marked as punctuation by spaCy's dependency labels. It has no special exclusion for *now* after punctuation. It tests forms and tags separately, deliberately omitting the source's matches on apparent tags inside unusual forms such as *today_rb*. Its notes document this reconstruction difference.

MFTE 1.6.0.2 [@mfte] includes *already* and further forms and contexts, with POS restrictions on only some alternatives. Its three adverbial inventories under `lexicons/mfte/` distinguish unrestricted forms, RB-restricted forms and alternatives without a starting word boundary. The rule also covers *prior to* and *so/thus far*, anchored on *prior* and *far*, and excludes *soon* immediately before *as*. Its FAR context accounts for conditional emphatic retagging, as in *so far really works*, using separate emphatic, quantifier and discourse-marker inventories. It reconstructs final TIME tags: concessive retagging can remove *yet*, while the later frequency pass removes *again*. *Once* belongs to that separate frequency category too; *then* is absent. These choices differ from CLEF's inclusion of repetition and frequency uses. The source spelling *foreever* and its inconsistent regex boundaries are preserved. The rule notes describe the remaining limits on earlier retagging and matching within unusual supplied forms.
