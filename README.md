# CLEF: The Catalogue of Lexico-grammatical English Features

CLEF is a unified, structured, machine-readable catalogue of linguistic features for multi-dimensional register analysis, corpus stylistics, authorship attribution, and any research that relies on counting lexico-grammatical features or measuring lexical properties of English texts.

CLEF synthesizes feature sets from multiple sources and will allow the addition of contributed features and detection rules. Each feature has a human-readable definition, machine-readable rules, examples with expected results, and source provenance. The catalogue is implementation-agnostic: it defines what each feature is and how to detect it declaratively.

Detection rules so far include matching text, lemma, POS tag, or more complex corpus query patterns (CQL), dependency tree patterns (Semgrex) and constituency tree patterns (Tregex). Work is also planned to support semantic tagging (USAS), and LLM-based annotation. Human annotation rules provide instructions and consume separately supplied occurrence records. Text measures calculate a single value from the words of a document.

The forthcoming companion library `pyclef` will provide a Python engine that interprets the catalogue’s rules against text using pluggable taggers. Others are free to also build implementations that consume this catalogue.

## This release

Work is considerably further along privately. I have released this proof of concept for initial feedback. It covers all 67 features in Biber (1988).

- Past tense
- Perfect aspect
- Present tense
- Place adverbials
- Time adverbials
- First-person pronouns
- Second-person pronouns
- Third-person personal pronouns
- Pronoun it
- Demonstrative pronouns
- Indefinite pronouns
- Pro-verb do
- Direct WH-questions
- Nominalizations
- Gerunds
- Other nouns
- Agentless passives
- By-passives
- BE as main verb
- Existential THERE
- THAT verb complements
- THAT adjective complements
- WH-clauses
- Infinitives
- Present participle clauses
- Past participle clauses
- Past participle WHIZ deletion relatives
- Present participle WHIZ deletion relatives
- THAT relatives on subject position
- THAT relatives on object position
- WH relatives on subject position
- WH relatives on object position
- Pied-piping relative clauses
- Sentence relatives
- Causative adverbial subordinators
- Concessive adverbial subordinators
- Conditional adverbial subordinators
- Other adverbial subordinators
- Prepositional phrases
- Attributive adjectives
- Predicative adjectives
- Total adverbs
- Type/token ratio
- Mean word length
- Conjuncts
- Downtoners
- Hedges
- Amplifiers
- Emphatics
- Discourse particles
- Demonstratives
- Possibility modals
- Necessity modals
- Predictive modals
- Public verbs
- Private verbs
- Suasive verbs
- SEEM and APPEAR
- Contractions
- Subordinator-THAT deletion
- Stranded prepositions
- Split infinitives
- Split auxiliaries
- Phrasal coordination
- Independent clause coordination
- Synthetic negation
- Analytic negation

All 67 features carry the `biber-1988` tag. It marks membership in Biber’s inventory. The `from` field on a reconstructed rule identifies the publication or tool it follows.

Past tense, present tense and perfect aspect have MAT, MFTE and pybiber reconstructions; perfect aspect also has a Biber rule. Place and time adverbials have Biber, MAT, MFTE and pybiber rules alongside CLEF contextual proposals. Their MFTE rules preserve the expanded word lists, selective POS restrictions and main retagging effects, with remaining limits documented. The section C pronoun features have CLEF contextual proposals alongside reconstructions from all three tools. MFTE reconstructions cover sections A–B, C1–C2, D, two features in E, both features in G, the three H1 complements, all four H2 features, three H4 subordinator categories, all four section I features, both section J measures, five section K features, all three section L modal classes, three section N features and both section O features. The rule notes explain the broader scope of DEMO, QUPR, MDNE and MDPREDall. Pro-verb DO has contextual proposals alongside Biber, MAT and pybiber rules; C3 is explicitly unsupported for MFTE because its auxiliary DO category is different. Direct WH-questions have Biber, MAT, MFTE and pybiber rules alongside a CLEF contextual proposal. MFTE uses a WH-word inventory and a nearby question mark, can count several WH-words in one question, and reproduces the earlier yes/no-question and question-tag conditions that can suppress its general WH branch. Remaining preprocessing limits are documented. The pybiber pro-verb rule reconstructs the token predicate and documents the separate document-level counting bug. Its WH-question rule uses POS tags, an immediately following aux dependency and sentence-position or punctuation context. The three nominal-form features have Biber, MAT and pybiber rules. MFTE’s extended mode supplies rules for nominalizations (NOMZ) and other nouns (NNother). Its eight semantic noun classes take precedence over both. Gerunds are explicitly unsupported because MFTE disables its GER detector. The Biber methods are a suffix test for nominalizations, human annotation for gerunds, and a noun-tag approximation to Biber’s dictionary lookup for other nouns. The Biber other-nouns rule excludes the results of the first two Biber rules and requires completed gerund annotations; missing annotation is not treated as zero. MAT uses a noun-tagged suffix test, an automatic gerund heuristic whose length test includes the POS tag, and a residual noun category after lexical and contextual retagging. MAT and pybiber reconstructions cover all 67 features in sections A–P. Pybiber uses a NOUN-only nominalization suffix test with a lexical exclusion list, an automatic gerund test based on endings and selected spaCy dependency labels with its own exclusion list, and a residual NOUN/PROPN category. Its notes document the document-level subtraction issue for hyphenated forms and other reconstruction limits. All three section E features have automatic contextual rules. Nominalizations use one rule on both parsers. Gerunds and other nouns have variants for UD and spaCy dependencies. Agentless passives and by-passives have CLEF contextual rules alongside Biber, MAT and pybiber rules. Both section F features are unsupported for MFTE. Its PASS and PGET tags distinguish BE and GET passives, and each covers passives with or without an agentive by-phrase. Biber and MAT distinguish BE sequences by whether *by* immediately follows the participle. MAT anchors on BE, accepts contracted *'s*, permits a split negator before a one-token subject and preserves conditional TO retagging; its notes distinguish source quirks from remaining retagging and combined-string approximations. Pybiber instead counts tokens labelled auxpass, assigning each to by-passives when lowercase *by* occurs two or three tokens later and to agentless passives otherwise. It can count BE or GET, but does not check the meaning or attachment of BY; its document-wide lookahead is reconstructed within each sentence. Section G covers BE as main verb and existential THERE, each with Biber, MAT, MFTE and pybiber rules alongside CLEF contextual proposals. MFTE counts BEMA and EX in both basic and extended output. It tests BE for BEMA before correcting THERE ahead of a modal. With THERE initially tagged RB in *there might be trouble*, the correction can yield EX after BE has already received BEMA. Biber tests BE followed immediately by selected grammatical categories, and THERE before BE with at most one intervening word or in the contraction *there's*. MAT allows one adverb or negator after BE, excludes a nearby preceding EX tag, and uses its earlier preposition and quantifier retagging. Its existential-THERE reconstruction counts EX tags surviving the modelled lexical retagging. The BE exclusion uses the earlier processing stage: TODAY loses EX before following BE is tested, while VERY retains EX until the later amplifier pass. Pybiber’s default counts finite BE labelled ROOT and looks for THERE with an EX-prefixed tag, independently of BE. Its compatibility setting also admits embedded finite BE with a non-auxiliary label.

All eighteen section H subordination features have Biber, MAT, pybiber and CLEF contextual rules. The two THAT complements and finite WH-clauses use separate UD and spaCy dependency patterns. Infinitives use a shared token pattern that allows multiple adverbs between TO and the first verb. The Biber complement, infinitive, relative and adverbial-subordinator rules retain the printed lexical and positional restrictions. The four participle-clause features and sentence relatives have manual `biber` rules because Biber requires functional hand editing; their separate `biber-candidates` rules expose the automatic stage before that review, not final Biber counts. The final Biber count for these features requires a completed human annotation. The notes document Penn-tag and dictionary approximations, unavailable tone-unit editing and source behaviours such as counting noun complements as object relatives. The Biber rules reuse the preposition list from section I and the verb examples printed in section M. MAT assigns all eighteen categories automatically. It counts infinitives on the surviving TO marker, participle clauses and WHIZ deletions on the participle, and sentence relatives on WHICH after punctuation. Its THAT categories depend on which tag survives successive passes. In extended mode MFTE counts THAT after listed stance verbs (`ThVSTNCall`) or adjectives (`ThJSTNCall`) and WH complements after listed stance verbs (`WhVSTNCall`). Infinitives are unsupported as a separate MFTE feature. Its `ToSTNCall` covers selected stance complements, and `SPLIT` includes split auxiliaries. MFTE’s constituency pass counts participle clauses under `VBGCls` and `VBNCls`, and reduced relatives under `VBNRel` and `VBGRel`. These require Stanza phrase-structure trees as well as the tagged words. The four CLEF reconstructions query the trees with Tregex and check the surviving MFTE tag at each anchor. MFTE searches for the first matching word sequence in the document and edits its combined word and tag strings in order. Repeated phrases and embedded tag-like text can therefore differ from CLEF’s position-based matches. In version 1.6.0.2 the GUI’s constituency option enables this pass. The command-line path used with `--path` leaves it disabled even when `--constituency_tagging` is supplied. For the three H1 complements, pybiber tests the token immediately after a verb or adjective. Its WH-clause count subtracts WH relatives across the document, so a relative elsewhere can cancel a complement that CLEF can identify. For infinitives, pybiber counts the TO marker even when the verb is elided, as in *I would like to, but I cannot*. For H2, pybiber uses spaCy’s dependency labels. It counts present and past participles labelled `advcl` or `ccomp` at document start or after a token labelled `punct`. For WHIZ deletions it counts participles labelled `acl` immediately after a common noun. For H3, pybiber uses the dependency label on THAT or the WH-word and the preceding Penn tags to identify subject and object relatives. The THAT object rule requires `dobj`, while the WH object rule also accepts `pobj`. Pied-piping requires an `IN` tag before a W-tagged WHO, WHOM, WHOSE or WHICH. Sentence relatives require only WHICH after punctuation. MFTE has no separate counts for the six H3 relatives. In H4, pybiber counts BECAUSE when a token other than OF follows. It uses Penn tags for concessives and conditionals. For other adverbial subordinators it counts `SCONJ` tokens labelled `mark` with several lexical exclusions. This includes unlisted markers such as BEFORE and UNTIL. MFTE’s CUZ, CONC and COND cover causal, concessive and conditional expressions. For example, MFTE counts IF in *even if* as concessive. It removed Biber’s residual OSUB category. The contextual H2 rules distinguish participle clauses from noun modifiers by their attachment. The H3 rules distinguish the position of the relative expression, pied-piping and attachment to a whole proposition. H4 tests the grammatical use of single- and multiword markers. All section H examples distinguish the linguistic target from the detector’s restrictions.

Section I covers features 39–42. Biber’s prepositional-phrase rule uses his 41 listed forms and distinguishes infinitival TO. The two adjective rules provide automatic candidates and a final count that incorporates Biber’s hand review of participle forms. His attributive category includes adjectives left over from the predicative test. Total adverbs counts the adverbs left after the exclusions for hedges, amplifiers, downtoners, place and time. Its section K word lists are recorded with their source. MAT counts the surviving primary tags PIN, JJ, PRED and RB. In *the room was warm and dry*, MAT can assign PRED to both adjectives. In *the room seems quiet*, QUIET retains JJ and enters the attributive count. Its total adverb count includes surviving WH adverbs and excludes emphatics such as REALLY. Pybiber counts the dependency label `prep` for prepositions. Its two adjective counts use neighbouring tokens and can overlap, as on COLD in *the water looked cold, clear and still*. Its total adverb count includes Penn adverb tags even on words counted separately as degree or time adverbs. MFTE counts IN, JJAT, JJPR and RB in its basic output. Its IN includes surviving infinitival TO. The adjective counts reflect successive retagging passes, and its RB count excludes adverbs reassigned to categories such as TIME and FREQ.

All four section I features have contextual rules for UD and spaCy. The prepositional-phrase rules distinguish a single complex preposition in *out of the boat* from the two heads in *from under the bridge*. The adjective rules count *useful* as attributive in *we need something useful* and predicative in *they found the map useful*. The total-adverb rules use syntactic roles and exclude place and time adverbials, hedges, amplifiers and downtoners. In *she often sings surprisingly well*, they count *surprisingly* and *well*.

Section J covers two text measures of lexical specificity. For type/token ratio (43), CLEF’s contextual rule averages the percentages of distinct forms across all complete 400-word windows, advancing one word at a time (MATTR-400). Biber uses the first window only. Both rules give no value for texts shorter than 400 words. For mean word length (44), CLEF adopts Biber’s rule and averages orthographic letters per word over the whole text. Both measures use CLEF’s orthographic word boundaries. Section J also has MAT 1.3.2 reconstructions. MAT reads its final tagged text, reports a raw type count for the selected window and rounds average word length to two decimal places. The TTR rule uses the 400-token setting and converts the raw count to percent. The word-length rule counts bytes in each retained form. Pybiber uses lowercased tokens consisting entirely of ASCII letters for both measures. Type identity includes the fine POS tag. Its default uses whole-document TTR when the shortest eligible document has at most 200 tokens, and moving 100-token windows otherwise. CLEF expresses its raw ratio as a percentage. Mean word length uses the whole document. MFTE reports both TTR and AWL. Its default TTR window uses up to 400 eligible tagged tokens, with shorter texts using their actual token count. AWL uses the whole document and excludes two further tags, AFX and NFP. Both CSV values are rounded to four decimal places. The worked examples include short texts, accented letters and a possessive.

Section K adds seven lexical classes (45–51). Each has a Biber rule and reconstructions of MAT and pybiber. The Biber rules for conjuncts and discourse particles use punctuation and sentence boundaries to approximate the published contexts. Downtoners and amplifiers share their inventories with the total-adverbs rule. Hedges and emphatics include multiword constructions. The demonstratives rule excludes section C’s demonstrative pronouns along with relative, complementizer and subordinating THAT. MAT reports separate counts for conjuncts (CONJ), downtoners (DWNT), hedges (HDG), amplifiers (AMP), emphatics (EMPH), discourse particles (DPAR) and demonstratives (DEMO). It assigns MORE OR LESS a single hedge count on MORE and counts ALTOGETHER as an amplifier even when it introduces a summary. Pybiber uses patterns over a document’s token/tag sequence for features 45–50. It counts THIS, THAT, THESE and THOSE as demonstrative determiners (51) when spaCy assigns the dependency label `det`. MFTE reports downtoners (DWNT), hedges (HDG), amplifiers (AMP), emphatics (EMPH) and discourse/pragmatic markers (DMA). It distributes conjuncts among several columns and combines demonstrative determiners with pronouns in DEMO, already reconstructed under section C. Neither has a separate section K count in MFTE.

Section L adds possibility modals (52), necessity modals (53) and predictive modals (54). Each Biber rule uses the forms listed for its class and includes contractions. In *May I leave in May?*, the possibility rule matches both instances of MAY. In *she’d leave*, the predictive rule uses the supplied modal tag to distinguish WOULD from contracted HAD. MAT counts the three classes separately as POMD, NEMD and PRMD. It checks the tag on WILL, so a noun-tagged *will* is excluded, while noun-tagged *must* still counts as NEMD. Pybiber requires MD in all three classes. It accepts the split stems CA, WO and SHA and counts straight-apostrophe *'d* as predictive whenever the supplied tag is MD. MFTE reports possibility (MDPOSSCall), necessity (MDNE) and prediction (MDPREDall) separately in extended mode. MDNE also includes modal NEED and selected HAVE TO and NEED TO forms. MFTE gives no separate total for OUGHT, SHOULD and MUST alone. MDPREDall includes GOING TO (GTO). The separate MDWS and MDWO columns give the predictive modal counts without GTO.

Section M adds public verbs (55), private verbs (56), suasive verbs (57), and SEEM and APPEAR (58). The Biber rules count finite lexical verbs in the present or past tense. In *she wrote*, WROTE counts as a public verb. In *she has written*, HAVE bears the tense. The first three rules share the lists used in section H and cover the examples Biber prints for each class. INSIST occurs in both the public and suasive lists, so both rules match *I insist that the figures were accurate*. The annotation marks only a public statement there. Feature 58 counts both named verbs, including a literal appearance such as *the moon appeared*. MAT reports a separate frequency per 100 tokens for each feature under PUBV, PRIV, SUAV and SMP. Its lists include nonfinite forms, so WRITTEN counts as PUBV in *we have written*. A verb can contribute to two columns. For example, MAT assigns both PRIV and SUAV to DECIDED. Pybiber also reports all four features separately. Its verb lists contain the same forms as MAT’s, including the same gap for PRETENDS. Pybiber counts a listed form with a Penn tag beginning with V unless spaCy labels it as punctuation. Its fourth column covers both SEEM and APPEAR.

MFTE 1.6.0.2 reports none of the four section M features separately. It uses the public, private and suasive verb lists together to detect [THAT deletion](features/clauses/subordinator-that-deletion/feature.md) in section N. Its extended verb categories follow Biber’s 2006 classification. For example, `COMM` includes both SAYS and RECOMMEND, and `EXIST` counts both SEEMS and FIT in *this key seems to fit*. [@mfte]

Section N covers reduced forms and dispreferred structures (59–63). MAT and pybiber report all five features separately. MAT gives frequencies per 100 tokens under CONT, THATD, STPR, SPIN and SPAU. Biber uses the words after ’S to distinguish *the pilot’s ready* from *the pilot’s ready meal*. MAT requires a straight apostrophe and a verb tag on *'s*. For subordinator-THAT deletion, *we [think]₁ [she]₁ kept the key* marks one gap. MAT, MFTE and pybiber count THINK, while the Biber rule counts SHE. For stranded prepositions, Biber tests for a listed preposition before a boundary. MAT looks for a preposition tagged PIN before a full-stop or comma tag. Both Biber split-verb rules require one or two adverbs and a base-form verb. MAT also accepts participles, so it counts *was recently opened*, a passive like Biber’s own split-auxiliary example. Pybiber uses only Penn tags for split infinitives. Its other four rules use spaCy dependency labels. When spaCy labels TO as `aux` in *to quietly leave*, pybiber counts both a split infinitive and a split auxiliary.

MFTE 1.6.0.2 reports contractions (`CONT`), subordinator-THAT deletion (`THATD`) and stranded prepositions (`STPR`) separately. It combines split infinitives and split auxiliaries in `SPLIT`. Both *to quietly leave* and *will soon open* contribute one to that count. Neither split feature has a separate MFTE rule. [@mfte]

Section O covers phrasal coordination (64) and independent clause coordination (65). MAT reports separate frequencies per 100 tokens for PHC and ANDC. If both tests match the same AND, MAT retains ANDC. Both Biber rules count AND. In *the pilot waved and smiled*, the two verbs satisfy the phrasal rule. In *the pilot waved, and she smiled*, the comma and SHE satisfy the clause rule. Without the comma, both Biber rules miss the link in *the pilot waved and she smiled*. Pybiber counts it because SHE is a subject immediately after AND. Its two coordination counts can overlap, and both accept any coordinator tagged `CC`, including OR and BUT. MFTE’s optional constituency pass reports phrasal coordination (`CCPhrs`) and clausal coordination (`CCCls`) separately. In *Mina packed ropes and blankets, and Jo checked the weather*, the first AND joins two plural nouns and the second joins two clauses. MFTE requires matching tree labels and can also count pairs of embedded clauses.

Section P covers synthetic negation (66) and analytic negation (67). In *we found no key*, the noun KEY licenses NO under Biber’s synthetic rule. In *we didn’t find a key*, N’T counts as analytic negation and also as a contraction (59). The synthetic rule counts NEITHER and NOR separately in *neither the key nor the lock*. MAT reports the two counts separately as SYNE and XX0. In *no little concern*, LITTLE retains its adjective tag and MAT counts NO. In *no few attempts*, FEW has already become a quantifier, so MAT misses NO. For contracted negation MAT requires a separate *n't* with a straight apostrophe and an adverb tag. Pybiber counts NO before FEW tagged as an adjective. Its analytic negation rule accepts the ending *n't* in a single token such as *didn't* as well as a separate *n't*. MFTE 1.6.0.2 reports one `XX0` count for both kinds of negation. In *Jo did not call, nor did she write*, NOT and NOR each contribute one to that total. Neither section P feature has a separate MFTE count.

The catalogue also includes five features used by the contextual past-tense rule: contracted perfect HAD, BE passives, GET passives, possessive and obligation HAVE GOT, and HAVE/NEED TO. They have their own definitions and examples. A broader passive feature brings BE and GET passives together. These six features fall outside Biber’s inventory.

Each feature is a directory under `features/` with its definition, its rules, and examples. [FORMAT.md](FORMAT.md) describes how the files are written.

Past tense also has a `contextual` rule alongside the `mfte` reconstruction. It references contextual rules belonging to six other features, including the existing perfect-aspect feature. Rules can reuse one another through `use: feature-id/rule-id`; each still detects and is evaluated against its own feature. The contextual rules are CLEF proposals. MFTE's influence and deliberate departures from its implementation are documented in their notes.

The contextual place- and time-adverbial rules use dependency roles to distinguish adverbial uses from nominal, attributive and prepositional uses. They reuse Biber's word lists, adding *here* and *there* for place and *already* and *then* for time. UD (`contextual`) and spaCy (`contextual-spacy`) variants accommodate noun-tagged date words, locative and temporal complements, and limited coordination. Degree and textual-reference exclusions improve place detection; semantic ambiguity, discourse-only time words, parser errors and the limited lexical inventories remain documented limits.

The section C contextual rules cover personal pronouns, IT, demonstrative and indefinite pronouns, and pro-verb DO. The personal-pronoun and IT rules use the same POS-based patterns with either parser, including independent possessives and a limited quoted-mention check. Demonstrative, indefinite and DO rules have separate UD (`contextual`) and spaCy (`contextual-spacy`) variants. Dependency roles distinguish pronouns from determiners and expressed auxiliaries from elliptical DO; further checks handle lexical DO complements and simple inverted questions. Parser errors, use-versus-mention distinctions and the meaning of DO remain documented limits.

The contextual direct WH-question rules use word order, POS tags, punctuation and dependencies to cover inverted, subject, elliptical and echo questions. They count the first WH-word in each question clause and retain the Biber and MAT reconstructions for comparison. The UD (`contextual`) and spaCy (`contextual-spacy`) variants also recognize a WH subject of the finite sentence root without requiring a question mark. Their notes distinguish these heuristics from a full grammatical analysis.

The contextual gerund rules use nominal and clausal dependency positions, auxiliary structure and limited coordination to identify nominal participle forms. Both other-noun rules exclude those gerunds and the same contextual nominalizations. The nominalization rule uses common-noun lemmas, suffixes and selected lexical entries to distinguish words such as *arrival* and *refusal* from *cement* and *city*. The report presents the UD (`contextual`) and spaCy (`contextual-spacy`) variants in the Contextual column under the matching parser selection. Activity-versus-object readings and parser ambiguities remain documented limits; the separate Biber methods retain the manual annotation step.

The section F contextual rules use the passive BE or GET dependency to find the participle on each parser. They then check which predicate an agentive *by*-phrase belongs to. In *the report was filed by Friday*, *filed* counts as agentless. In *the report was filed by the clerk by noon*, the clerk supplies the agent. A trailing agent can be shared in *the parcels got sorted and packed by the volunteers*. Each detected participle counts in exactly one of the two features. Attachment errors and ambiguous meanings of *by* can change the classification.

The section G contextual rules distinguish two occurrences in *there is going to be a delay*. The existential-THERE rule counts *there*, and the main-verb BE rule counts the infinitive *be*. Both rules have UD and spaCy variants. The BE rules also use coordination to distinguish *I was ready, and Jo was too* from *the first parcel was delivered, and the second was too*.

Features can declare strictly broader features with `subsumed_by` in their definitions. BE passives, GET passives, agentless passives and by-passives are subsumed by passives. Contracted perfect HAD falls under both past tense and contractions. Split infinitives fall under infinitives, and stranded prepositions under prepositional phrases. Auxiliary choice and the presence of an agentive by-phrase are separate distinctions: the two Biber features include BE and GET occurrences even though their Biber detectors only test BE. These relationships describe feature occurrences independently of detection rules. The validation report presents their transitive reduction as a Hasse diagram.

## Validation

The [validation report](https://jtauber.github.io/clef-validation/) scores detection rules on the catalogue’s linguistic examples. The companion `clef-validation` repository also compares reconstructions with MAT, MFTE and pybiber on saved parser output and controlled inputs. Source-tool diagnostics record quirks such as reading an apparent POS tag from inside a word. Hand-built examples with ordinary words and tags can test CLEF rules directly.

## Source citations

The initial features follow Biber [@biber_1988]. Examples credited to Le Foll [@le_foll_2024] come from Appendix C, "Linguistic Features", of the book's [online supplements](https://elenlefoll.github.io/TextbookMDA/AppendixC.html), available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). CLEF has adapted their formatting and added occurrence annotations and explanatory notes.

For MAT, we cite Nini's 2019 chapter [@nini_2019], as [requested by its author](https://sites.google.com/site/multidimensionaltagger/about). The MAT rules and lexicons in this catalogue are reconstructed from version 1.3.2 [@mat].

MFTE is described by Le Foll and Shakir [@le_foll_shakir_2025]. Following its authors' [citation guidance](https://github.com/mshakirDr/MFTE#citation), we also cite MFTE Python 1.0 [@mfte_python_2023] and Stanza [@stanza_2020]. The rules labelled `mfte` and the MFTE lexicons in this catalogue are reconstructed from version 1.6.0.2 [@mfte]. The contextual tense, aspect, BE-passive and GET-passive rules draw on that method as CLEF proposals. The section F contextual rules use a separate dependency analysis.

For pybiber, we cite David Brown's software, version 0.3.1 [@pybiber], from which the rules are reconstructed.

Full references are in [references.bib](references.bib).

## Licence

Copyright © 2026 James K. Tauber.

CLEF's original content is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International licence](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). See [LICENSE](LICENSE) for the full terms.

This licence covers the rights held by CLEF's contributors. Any third-party rights and licence terms applying to source material remain unaffected.

## Who is responsible

This work is being undertaken by James K. Tauber, a doctoral candidate in Michaela Mahlberg’s Text and Language Lab at Friedrich-Alexander-Universität Erlangen-Nürnberg.
