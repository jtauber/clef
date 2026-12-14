# CLEF format

This document describes the layout of this repo and the format used for features.
The format will be expanded as new features are added.

## 1. Layout

```
README.md                      catalogue overview
LICENSE                        CC BY-SA 4.0 licence text
FORMAT.md                      this file
references.bib                 every work cited
lexicons/
  <origin>/                    source citation key
    <name>.txt                 a word list from that source
features/
  <group>/                     a grouping of features
    README.md                  the group’s name and description
    <feature-id>/              a feature
      feature.md               definition, conventions and notes
      rules.yaml               rules for counting or measuring it
      examples.txt             annotated examples for an occurrence feature
      examples.yaml            worked examples for a scalar feature
```

Use the examples file for the feature’s result type. Names in angle brackets are placeholders. Each group can contain multiple features, and each source can have multiple lexicons.

Every feature belongs to a group. A group’s `README.md` has a `# Name` line, then a one-paragraph description.

## 2. Identifiers

- A feature’s id is the name of its directory, in lower case with hyphens (`past-tense`). Ids are unique across all groups.
- A rule’s id is unique within its `rules.yaml`.
- A reference to a rule is `<feature-id>/<rule-id>`, for example `be-passives/contextual`. Feature ids are unique across groups, so the group is omitted.
- A citation key is a key in `references.bib`: letters, digits and underscores (`biber_1988`).

## 3. feature.md

```markdown
---
tags: [tense, biber-1988]
unit: finite verb form
---
# Past tense

Finite verbs in past tense form.

## Conventions

- Irrealis *were* counts: *if I were rich*.
- *had* in *had better* is treated as a modal auxiliary and does not count.

## Notes

[@biber_1988, p. 223] defines past tense through his tagger.
```

- The **front matter** (YAML between `---` lines) requires `tags` and `unit`, and optionally accepts `result` and `subsumed_by`. `tags` is a list of facets for browsing: linguistic categories (`tense`, `aspect`) and membership in source inventories (`biber-1988`). For an occurrence count, `unit` names the counted object, such as a `finite verb form`. For a scalar, it names the unit of the value, such as `letters per word`.
- `result` defaults to `count`. Use `result: scalar` for one numerical measurement per text.
- `subsumed_by`, when present, is a list of ids of strictly broader features (section 3.1). It is independent of tags and rule references.
- The first line of the body is `# Name`: the feature’s **name**.
- The first paragraph after the name is the **definition**. It must stand alone and identify what is counted or measured.
- `## Conventions` is a bullet list of the decisions that affect what counts: borderline cases, contractions, senses left out. Each bullet is one decision. Explanation goes in the notes.
- `## Notes` describe the feature and how it is detected. They do not report findings about it, such as factor loadings or which registers use it more: those are results of particular studies on particular corpora.

The `biber-1988` tag identifies membership in Biber’s inventory [@biber_1988]. The README states how much of each source inventory is currently included. Rule provenance is recorded separately with `from:` in `rules.yaml`.

Citations use Pandoc’s syntax: `[@biber_1988]`, `[@biber_1988, p. 223]`. The key must be in `references.bib`.

### 3.1 Feature subsumption

An occurrence feature may declare that its occurrences are a proper subset of those of another occurrence feature. Only occurrence features participate in this relation.

```yaml
# In be-passives/feature.md
---
tags: [voice]
unit: passive predication
subsumed_by: [passives]
---
```

`subsumed_by` lists feature ids, not group names, tags or rule ids. Omit it, or use an empty list, when no broader relationship is declared. An omission leaves the relationship unspecified; it does not assert disjointness. Each listed id must be valid, unique within the list, and identify a different feature present in the catalogue. Multiple broader features are allowed.

Every occurrence of the narrower feature must also be an occurrence of the broader feature, with the same underlying counted object. Unit descriptions may differ in specificity, as with a contracted perfect auxiliary and a finite verb form, but the counting conventions must be compatible. This is an assertion about feature definitions, independent of what particular detection rules return. Structural validation cannot establish linguistic subsumption or unit compatibility from their prose descriptions.

The initial relationships are BE passives and GET passives under passives, and contracted perfect HAD under past tense. Contracted perfect HAD is not placed under perfect aspect: the contracted auxiliary and the perfect predicate are different counted objects. The presence of one can entail the presence of the other without being occurrence subsumption. Neither presence entailment nor rule dependency belongs in this relation.

Relations compose transitively: if A is subsumed by B and B by C, A is subsumed by C. The stored links express strict subsumption, so self-links and cycles are invalid. Together with implicit self-comparisons, this defines a partial order on feature ids. Equivalent definitions must not be encoded as a cycle; an explicit equivalence mechanism is outside this version of the format.

Authors may list a broader feature even when it is already implied through another listed feature. Consumers can derive the transitive closure and the cover relation (the transitive reduction). A Hasse diagram displays only cover links, with broader features above narrower ones. Unconnected features have no declared relationship; the diagram does not infer one from names, tags, shared examples or rule references.

Subsumption does not inherit rules, copy examples, generate detections or add feature counts together. A broader detector may miss a narrower detector's result, or the narrower detector may overcount. Such disagreements concern detection methods and do not automatically invalidate the semantic declaration. Comparing detector outputs requires compatible annotations and an explicit choice of rule pair and occurrence alignment; this format does not select those implicitly.

## 4. rules.yaml

A feature’s `rules.yaml` lists the rules CLEF proposes and those taken from publications and tools. Each rule independently produces the feature’s occurrence count or scalar value for a text. The first rule is the default. CLEF’s own rules come first, then those from publications, then those from tools.

```yaml
rules:
  - id: xpos
    match:
      - cql: |
          [xpos="VBD"]
    note: |
      Taggers give *had* in *had better* VBD, so this rule counts it against
      the conventions.

  - id: mat
    from: mat
    match:
      - cql: |
          [xpos="VBD"]
    unless:
      - cql: |
          [form=$mat/quantifiers%c]
      - cql: |
          [form=$mat/emphatics%c]
      - cql: |
          @[form="do|does|did|doing|done"%c] [xpos="V.*" & form!=$mat/quantifiers%c]
    note: |
      MAT 1.3.2 retags DO directly followed by a verb as an emphatic.
      It also retags its quantifier forms as QUAN and its unconditional
      emphatic forms as EMPH, regardless of their supplied POS tags.
      Quantifiers are retagged first and cannot supply the verb after DO.
      Emphatics are retagged from left to right, so a following emphatic
      still supplies its input tag to the DO check. Other lexical and
      contextual retagging remains only partly represented.
```

| Key | Meaning |
|---|---|
| `id` | required; lower case with hyphens, unique in the file |
| `match` | a list of patterns producing candidate occurrences |
| `scope` | `sentence` (default) or `document` for CQL matching (section 5). Subtraction implies `document`. |
| `measure` | a scalar calculation over one text, as defined below |
| `unless` | a list of exclusion patterns; a candidate is dropped when its detection overlaps an exclusion detection (the same anchor token for token patterns) |
| `from` | the citation key of the publication or tool whose rule this is; left out for a rule CLEF proposes |
| `at` | where in that work: page, file and line |
| `tagsets` | the tagsets the rule’s patterns use, where they differ from the defaults (section 5.1) |
| `multiplicity` | optional `per-pattern` for separate assignments at the same anchor (section 5, Occurrences and anchors) |
| `projection` | optional document-level placement of occurrence tags after matching (section 5.6) |
| `subtract` | optional list of rule totals to deduct from the document’s candidate count (section 5.7) |
| `note` | Markdown: known misses and over-counts, and why the rule is written as it is |

An occurrence rule requires `match`. A scalar rule requires `measure` and omits `match`, `scope`, `unless`, `tagsets`, `projection`, `multiplicity` and `subtract`.

Each entry under `match` or `unless` has exactly one query key. A document-scoped `cql` entry can also specify `wrap_left` (section 5.2). Use `cql` for a token pattern, `semgrex` for a dependency pattern or `tregex` for a constituency pattern. The other choices are `use` for a feature rule reference (section 5.4) and `manual` for human annotation instructions (section 5.5). A direct manual rule has one `match` entry and no `unless` or `tagsets`. Compose its results with other rules through `use`.

Write patterns as YAML literal blocks (`cql: |`) to preserve backslashes and line breaks. For a Tregex pattern that wraps across lines, use a folded block (`tregex: >-`) so the engine receives one line (section 5.6).

### Whose rule it is

A rule with `from:` aims to reconstruct the cited source’s method. Use document scope for a CQL rule when the source reads context across sentences. Section 5.7 describes document subtraction. Scalar rules operate on a complete supplied text. Preserve source quirks observable on input supported by the rule’s annotation profile. A rule without `from:` is one CLEF proposes.

When CLEF adopts a source’s method unchanged, keep the source rule first with its original id and `from:` citation. Explain the decision in `feature.md` and omit a duplicate `contextual` rule. For example, CLEF adopts `mean-word-length/biber` for the whole text.

Documented exceptions are allowed where the source's processing model cannot be represented faithfully, for example when behaviour depends on unavailable document context or preprocessing. The rule's note must describe the difference and why it is retained. It must also identify other known approximation limits, such as omitted retagging passes. Recorded differences remain mismatches in reconstruction-fidelity comparisons.

A source can serialize several fields into one string and then read part of a word as a tag. CLEF implementors should use the declared fields. If reproducing a quirk would require reinterpreting a source tool’s delimiters or accepting a fabricated annotation outside the declared profile, document it as a source-tool diagnostic. A source bug that changes the result on an ordinary supported input still belongs in the reconstruction assessment.

Rules for a feature share the same examples. For occurrence rules, use input annotations compatible with the declared tagsets. A miss or over-count can arise from the input annotations, a difference between the reconstruction and its source, or the source's treatment of the feature differing from CLEF's conventions. Comparisons with source output on the same supplied annotations check reconstruction fidelity separately. Rule notes distinguish known reconstruction limits from the source's own misses and over-counts.

### Text measures

A scalar rule specifies its word input, a statistic and any sampling parameters. Biber’s type/token ratio uses the first 400 eligible words of one text.

```yaml
measure:
  input: orthographic-words
  first: 400
  statistic: type-token-percentage
```

CLEF’s contextual rule uses a moving window of the same size (MATTR-400).

```yaml
measure:
  input: orthographic-words
  window: 400
  statistic: moving-average-type-token-percentage
```

With `input: orthographic-words`, read the original text across sentence boundaries. The following CLEF conventions determine which words enter the calculation.

1. Normalize the text to Unicode NFC. A word component is a run of letters (Unicode category L, each optionally followed by combining marks of category M) or decimal digits (Nd), in any combination.
2. Take each maximal sequence of components joined by an internal apostrophe (`'` or `’`) or hyphen (`-`, U+2010 or U+2011). A single component also qualifies. Keep the sequence as one word if it contains a letter. Thus *don’t*, *re-enter* and *B2B* each supply one word, while *2024* supplies none.

For both type/token statistics, map the listed apostrophes and hyphens to their ASCII equivalents, apply Unicode default case folding, then normalize to NFC. Compare the resulting forms without POS tags or lemmatization. Inflected forms remain distinct.

For `type-token-percentage` and `mean-letter-count`, use the whole text or specify `first` to select exactly that many words from the start. For `moving-average-type-token-percentage`, specify `window` to set the number of words in each window. The two parameters are mutually exclusive and take positive integers. Return `null` if there are no eligible words or too few to fill the requested sample or window.

| `statistic` | Calculation on the selected words |
|---|---|
| `type-token-percentage` | Divide the number of distinct word forms by the number of words and multiply by 100. |
| `moving-average-type-token-percentage` | Calculate `type-token-percentage` for every complete window, starting at the first word and advancing one word at a time. Return the arithmetic mean of the unrounded percentages, giving each window equal weight. |
| `mean-letter-count` | Count the letters (category L) in the selected NFC word forms before case folding. Divide their sum by the number of words. Internal punctuation, digits and combining marks add no letters. |

For a text of `n` eligible words and a window of `w` words, there are `n - w + 1` windows when `n >= w`. For MATTR-400, 399 words give `null`, 400 words give one percentage and 401 words give the mean of two percentages. Each text is independent of the others in the corpus. Section 7.2 describes the worked examples.

#### MAT-tagged text

`input: mat-tagged-forms` takes the final MAT 1.3.2 macOS tagged document for the supplied text [@mat]. Read its bytes in document order. When that input is missing, the rule cannot be evaluated. An explicitly supplied empty document is a separate case.

Use the analyser’s field boundaries. Replace line feeds with spaces, then split on runs of ASCII whitespace as Perl’s `split /\s+/` does on bytes. Discard trailing empty fields. Leading whitespace before a nonempty field produces one initial empty field. Discard a field if it contains an underscore followed by a non-word byte, a bracketed word matching `\[\w+\]`, or the literal substring `_POS`. Here `\w` is an ASCII letter, digit or underscore. For each remaining field take the bytes before its first underscore, or the whole field if it has none. A retained empty form occupies one position. If the result has zero positions, both MAT measures are unavailable because the source fails before writing its statistics row.

| `statistic` | Calculation |
|---|---|
| `mat-type-token-percentage` | Requires `first: 400`. Take exactly 400 positions from the start, using an empty byte string for each missing position. Lowercase ASCII A–Z and count distinct byte strings. MAT’s raw TTR is this count. Divide by four to express it in percent on the scale MAT uses before computing the dimension score. |
| `mat-average-word-length` | Uses the whole document and omits `first`. Divide the total length in bytes by the number of retained forms and round the quotient as Perl’s `sprintf("%.2f", …)` does. The reported AWL is in bytes per retained token. The feature’s linguistic target remains letters per orthographic word. |


#### Pybiber-tagged tokens

`input: pybiber-tagged-tokens` uses pybiber’s ordered document, token form and fine POS tag columns [@pybiber]. Preserve the input batch for the default type/token calculation. A single document supplied on its own is a batch of one. In either statistic, retain tokens whose Unicode lowercase form matches the entire ASCII pattern `[a-z]+`. A document present in the token table with no eligible tokens receives zero. An empty document with no rows has no source result. Missing tagged input cannot be evaluated.

| Statistic | Calculation |
|---|---|
| `pybiber-type-token-percentage` | Form a type from the lowercased token and lowercased fine POS tag. Use the shortest positive eligible document length in the batch. At 200 or fewer, divide the number of types in each document by its eligible tokens. Above 200, average that ratio over all complete, overlapping 100-token windows within each document, advancing by one token. Multiply either ratio by 100. |
| `pybiber-mean-word-length` | Divide the sum of character lengths of the eligible lowercased forms by the number of eligible tokens in the document. |

These statistics omit `first`. The pybiber rules specify the 0.3.1 defaults. Its optional forced whole-document TTR and alternative window sizes are separate settings.

#### MFTE-tagged text

`input: mfte-tagged-forms` takes the final MFTE-tagged document passed to the statistics step in MFTE 1.6.0.2 [@mfte]. Both basic and extended tagging feed the same calculation. Read the file as UTF-8, ignoring invalid bytes. Replace each line break (LF, CRLF or CR) with a space and split on runs of ASCII spaces. Tabs within a field stay there.

For TTR, keep fields that match `^\S+_\S+$` and pass MFTE’s exclusions. Discard a field containing a bracketed word (`\[\w+\]`), any of `_-LRB-`, `_-RRB-`, `_POS`, `_FPUH` or `_HYPH`, or a match for `.+_\W` or `.+_SYM`. These tests search the whole field using Python’s case-sensitive Unicode regex semantics. For AWL, also discard any field containing `_AFX` or `_NFP`. Each retained field contributes the spelling before its first underscore.

| Statistic | Calculation |
|---|---|
| `mfte-type-token-percentage` | Requires `first: 400`, MFTE’s default setting. Select up to 400 eligible tokens from the beginning of the document. Divide the number of distinct Python-lowercased spellings by the number selected. Multiply the CSV’s four-decimal ratio by 100 to express it as a percentage. |
| `mfte-average-word-length` | Omits `first`. Sum the lengths in Unicode code points of the eligible spellings as written. Divide by the number of AWL-eligible tokens in the whole document and use the four-decimal CSV value. |

MFTE rounds both columns with pandas `DataFrame.round(4)` when writing the raw and normalized CSVs. A file with no word character is skipped. If the file passes that check but no token qualifies for AWL, MFTE encounters division by zero before it writes either measure. For a supplied document in either case, both rules return an unavailable value. Missing tagged input is a separate evaluation failure.

### Occurrences and anchors

A token-pattern match produces a candidate occurrence with a **span**, containing the match and its context, and an **anchor**, a single token identifying what the rule has detected.

| Pattern | Span | Anchor |
|---|---|---|
| `cql` | the whole match | the token marked `@`; for a single-token pattern, that token is the implicit anchor |
| `semgrex` | from the leftmost to the rightmost matched node | the pattern’s first node |
| `tregex` | the tokens under the root node of the match | the token at the leaf or POS node named `=anchor` |
| `use` | the referenced rule's surviving matches and their context | the rule's anchors after its own exclusions, or its manual occurrence pieces |

Every CQL, Semgrex or Tregex pattern must produce exactly one anchor token per match. A CQL pattern that can match more than one token must explicitly mark its anchor with `@`. This requirement applies to both `match` and `unless` patterns.

Anchors determine exclusions, counting and evaluation:

- **Exclusions**: drop a candidate when its anchor token is also the anchor of an `unless` match.
- **Counting**: by default, surviving candidates sharing an anchor count once. With `multiplicity: per-pattern`, each matching entry in `match` contributes once per surviving anchor, even when another entry also matched there. Several paths through one entry still count once. An exclusion removes every assignment on that anchor. Return repeated indices and occurrence spans for source comparisons. Gold scoring still pairs distinct positions, with the raw assignment count reported separately.

  Use this only to reproduce independent tag assignments. For example, MFTE can assign HDG to ABOUT before a number and add HDG again after AT. The option requires sentence scope, CQL matches and automatic exclusions. It cannot be combined with projection or subtraction. A rule with this option cannot be referenced by `use`.
- **Evaluation**: compare the detection’s anchor with the marked pieces of an annotated occurrence, as described in section 7. The surrounding span does not determine whether the detection is correct.

An exclusion can therefore name context without excluding that context. For example, `@[form="did"%c] [xpos="VB.*"]` excludes a candidate anchored on *did*, not one anchored on the following verb.

A token-pattern detection has one anchor token. An annotated occurrence may have several marked pieces, allowing different rules to identify the same construction through different anchor positions. The span remains available for displaying the detection in context.

Manual detections instead have one or more character-offset pieces identifying one occurrence. They need no token anchor. Each occurrence counts once, even if its pieces overlap several tokens. When composing rules, drop a candidate if any of its detection pieces overlaps any exclusion piece. Identical surviving piece lists count once; do not split a manual occurrence into token detections. For automatic patterns, each anchor supplies one piece, so this preserves the same-anchor exclusion and deduplication rules above.




## 5. Patterns

By default, evaluate `match` and `unless` inside each supplied sentence. Semgrex and Tregex always use sentence scope. For rules with `projection`, place the resulting tags across the document after sentence matching (section 5.6).

A CQL rule with `scope: document` reads all sentences in one document in order. Retain every token, including punctuation. Do not insert separators or carry context to another document. Both positive and negative context can cross sentence boundaries. For example, pybiber’s sentence-relative rule can count an initial WHICH after the preceding sentence’s final punctuation.

```yaml
scope: document
match:
  - cql: |
      [upos="PUNCT"] @[form="which"%c]
```

In either scope, `<s>` and `</s>` remain zero-width assertions at the supplied sentence starts and ends. In document scope `(?<! [])` tests for the absence of a preceding token in the document. Resolve exclusions and duplicate anchors by token identity. Return each anchor in its original sentence at its original token index, even when its context lies in another sentence. Document subtraction (section 5.7) returns a count only.

### 5.1 Annotation layers

Patterns refer to token annotations by their [CoNLL-U](https://universaldependencies.org/format.html) field names:

| Attribute | Contents | Default tagset |
|---|---|---|
| `form` | the word as written | none |
| `lemma` | the lemma | none |
| `upos` | universal part of speech | Universal Dependencies |
| `xpos` | language-specific part of speech | Penn Treebank |
| `feats.<Name>` | one UD morphological feature, such as `feats.Tense` | none |
| `deprel` | the dependency relation to the head | Universal Dependencies v2 |

A rule whose tool uses other labels says so with `tagsets`. pybiber’s dependency-based rules use the ClearNLP-derived dependency labels produced by spaCy’s standard English models, so they declare `tagsets: {deprel: clearnlp}`.

A Tregex pattern requires a separate sentence-level `constituency` layer. Declare its label scheme with `tagsets: {constituency: penn}` for Penn Treebank-style constituency trees. The tree’s POS nodes keep the parser’s labels even when a CQL pattern in the same rule reads a different `xpos` scheme.

### 5.2 CQL

Token patterns use a subset of the [CQP](https://cwb.sourceforge.io/files/CQP_Manual/) Corpus Query Language, plus lexicon references, `feats.X` and the context assertion described below:

```
[xpos="VBD"]                                      one token
[form="did"%c]                                    %c: ignore case
[upos="VERB|AUX" & feats.Tense="Past"]            & and, | or
[(form="'s" & xpos="VBZ") | form="hath"%c]        ( ) grouping
[xpos!="VBD|VBN"]                                 != not equal
[form!=$mfte/stative-verbs%c]                     a lexicon: lexicons/mfte/stative-verbs.txt
@[lemma="have"] [xpos="RB.*"]{0,2} [xpos="VBN"]   a sequence; {n,m} repetition
[] @[xpos="VBN"]                                  [] is any token
[lemma="be"] @[xpos="VBD"]                        @ marks the anchor token
(<s> | [xpos="W.*"]) @[lemma="have"]              alternatives; <s> is the start of a sentence
<s> @[] [] </s>                                   exactly two tokens occupying the whole sentence
@[xpos="VBN"] ([form="and|or"%c] [xpos="VBN"])*   a repeated group; * allows zero or more repetitions
```

- A quoted value is a regular expression (Python syntax) that must match the **whole** attribute value: `"VB.*"` matches VBD, and `".*ed"` matches *walked* but not *walking*.
- Matching is case-sensitive unless `%c` is given.
- Parentheses can group token sequences. `*` repeats a token or group zero or more times, with no fixed upper limit.
- `$origin/name` matches if the attribute equals any entry of the lexicon `lexicons/origin/name.txt` (with `%c`, ignoring case).
- Within a quoted CQL regular expression, `${origin/name}` inserts a non-capturing group of literal lexicon alternatives. Entries are escaped, so punctuation in them retains its literal meaning. The reference must match the attribute named in the lexicon metadata and must occur outside a character class. Escape the dollar sign to match a literal `${...}` string. The complete expression still matches the whole attribute value, and `%c` applies to the complete expression.

For a source that matches ASCII words on bytes, a pattern can scope ASCII word boundaries and case matching to part of a quoted value. The MAT 1.3.2 macOS BE shortcut, preposition inventory and coordinator test before THAT use this convention. In `[form=".*(?a:\b(m|re))(_.*)?"%c]`, both an apostrophe and a non-ASCII letter can precede the suffix. An ASCII letter cannot. This models the boundary before a literal ASCII suffix. It leaves the token, Unicode character offsets and other patterns unchanged.

For example, `[form=".*\b${mat/place-adverbials}(_.*)?"%c]` matches a listed place adverbial at a word boundary within the token. The optional ending `(_.*)?` allows a literal underscore followed by zero or more characters. An underscore has no special meaning in CQL. Here it matches a character in `form`; CLEF keeps the word form and its POS tag in separate attributes.

That optional ending reproduces a detail of MAT's matching. MAT combines each word and its tag into a string such as `west_RB`, then searches for patterns such as `\bwest_`. The underscore it finds can be either the separator before the tag or an underscore already inside the word form:

| CLEF `form` (with `xpos="RB"`) | MAT's combined string | What `(_.*)?` matches in CLEF |
|---|---|---|
| `north-west` | `north-west_RB` | Nothing: `west` is at the end of `form`. |
| `west_extra` | `west_extra_RB` | `_extra`, which is part of `form`. |

The first case would match without `(_.*)?`; the second needs it to reproduce MAT's behaviour on a supplied form containing an underscore. In both cases, the whole token is the anchor.

CLEF also supports `(?<! sequence)`, a negative lookbehind assertion over tokens. It succeeds at the current position only when no match of `sequence` ends there. It consumes no tokens and cannot contain `@` anchors. Its constraints still contribute annotation requirements. The sequence may contain alternatives, bounded or unbounded repetition, sentence boundaries and nested assertions. It uses the rule’s evaluation scope.

For example, `@[form="where"] []{1,15} (?<! [form="she"] [form="was"]) [form="\?"]` rejects a candidate question mark immediately preceded by SHE WAS. A later question mark can still satisfy the same pattern. Another `match` pattern for the same WH-word can also succeed independently. This differs from a rule-level `unless`, which removes the anchor from all of the rule's matches. The assertion only checks context. It adds no tokens to the matched span and produces no detection.

#### Document edges

In document scope, `<doc>` and `</doc>` assert the start and end of the whole token sequence. A negative test on a missing following token can use `</doc>`. For instance, a past participle just before a sentence break still has a following token if another sentence follows in this document.

A CQL pattern can opt into the negative array indexing used by MAT 1.3.2. With `wrap_left: n`, a positive integer, a match can start up to `n` token positions before the start of the document. Index −1 reads the final token, −2 the penultimate token and so on. An index before −(document length) is unavailable. These positions supply context only. Only anchors at ordinary nonnegative positions count. No lookahead past the end is possible. Sentence and document boundaries stay at their supplied positions. The option applies to one pattern, including its context assertions, in `match` or `unless`. It defaults to no wraparound.

```yaml
scope: document
match:
  - cql: |
      [xpos="\W.*"] @[form="well"%c]
    wrap_left: 1
```

This simplified discourse-particle test can use the full stop at the end of *Well, I agree.* to license initial WELL. MAT checks the preceding tag from the particle. In contrast, the sentence-relative rule looks forward from punctuation to WHICH and omits `wrap_left`. Neither rule reads a token from another document.

### 5.3 Semgrex

Dependency patterns use [Stanford Semgrex](https://nlp.stanford.edu/software/tregex.shtml) syntax, with node attributes named as in section 5.1 and relation names from the rule’s `deprel` tagset:

```
{xpos:VBN} >aux {lemma:have}                  a node with an aux dependent
{} >aux {lemma:have} >/aux|cop/ {xpos:VBN}    two relations from the same node
{xpos:VBN} >aux {form:/'d/}                   a /regex/ value
{lemma:have} </aux|auxpass/ {}                a node that is the aux or auxpass dependent of another
{lemma:have} <aux ({} >cop {form:been})      an auxiliary whose head has copular been
```

`{}` is any node, and `/.../` is a regular expression that must match the whole value or relation name. Relations written after a node all start from that node. Parentheses let a related node have its own relations: in the last example, `>cop` starts from the head of HAVE. The anchor of a match is still the first node, HAVE in that example.

### 5.4 Reusing feature rules

An occurrence rule can reference another occurrence rule with `use: <feature-id>/<rule-id>` in its `match` or `unless` list. The reference identifies an ordinary entry in the named feature's `rules.yaml`; reusable rules have no separate directory or format. Always specify the rule id: references do not choose a feature's default rule automatically.

For example, the contextual past-tense rule uses:

```yaml
match:
  - cql: |
      [xpos="VBD"]
  - use: contracted-perfect-had/contextual
unless:
  - use: perfect-aspect/contextual
  - use: be-passives/contextual
  - use: get-passives/contextual
  - use: have-got/contextual
  - use: have-need-to/contextual
```

Under `match` and `unless`, a reference and its caller must have the same scope. Document scope allows CQL and references to other document-scoped CQL rules. Retrieve manual results for the same complete underlying text. Apply the referenced rule’s own exclusions and merge duplicate detections before returning the result. A reference under `match` contributes those detections as candidates. Under `unless` it excludes candidates overlapping those detections (the same anchor for token patterns). It never removes the whole surrounding phrase or changes any input annotation. Evaluate feature counts separately, without adding dependency counts to the caller.

Anchor choice is part of the referenced rule's behaviour. In *She had left*, the contextual perfect rule anchors on *left*, so the past-tense rule can exclude that participle while retaining *had*. Another perfect rule anchored on HAVE would not be an interchangeable exclusion. References cannot override anchors or select another rule as a fallback.

References can nest and may point to rules declared later in the catalogue, including other rules in the same feature. They must resolve uniquely. Circular references are invalid, including self-references and cycles through exclusions. `use` references a complete rule; it is not text substitution inside a CQL, Semgrex or Tregex pattern and cannot be quantified.

Each rule declares its own nondefault tagsets. Its defaults are those in section 5.1, independent of its caller. Rules require compatible annotation schemes for all their direct patterns and all referenced rules, including exclusions. Conflicting requirements or an explicit caller declaration that contradicts a referenced rule's requirement are invalid; callers cannot reinterpret another rule's tags.

Feature definitions, counting conventions and examples remain independent of their detection methods. A reused rule is evaluated against its own feature's examples as well as contributing to its callers. Provenance remains attached to each rule: referencing a reconstruction does not automatically make the caller a reconstruction of the same source. All rules must be valid, including ones not referenced elsewhere.

### 5.5 Manual annotation

A `manual` entry supplies instructions for a human annotator instead of a token query:

```yaml
rules:
  - id: biber
    from: biber_1988
    at: Appendix II, section E, no. 15, p. 227
    match:
      - manual: |
          Mark each participle form serving a nominal function,
          applying this feature's counting conventions.
```

The instructions specify how to find and mark occurrences, including borderline cases. They are not executable code. A consuming application supplies the results separately from `examples.txt`, keyed by the exact underlying text and the explicit feature and rule ids. A YAML or JSON bundle has this shape:

```yaml
format: 1
annotations:
  - feature: gerunds
    rule: biber
    status: complete
    text: Swimming relaxes me.
    occurrences:
      - pieces: [[0, 8]]
```

`format` is the integer 1. Each record requires `feature`, `rule`, `text` and `status`, and identifies a direct manual rule in the catalogue. There can be only one record for each feature/rule/text combination. Optional `annotator` and `note` fields contain nonempty text for attribution and explanations. No other bundle or record fields are defined in this version.

`status` is `complete` or `incomplete`. A complete record requires an `occurrences` list, which may be empty: `complete` with `occurrences: []` means the whole text was reviewed and no occurrences were found. An incomplete record may omit the list or retain partial work, but none of its occurrences are evaluated. Missing and incomplete records mean not evaluated, never zero. If a decision cannot be resolved from the text, leave the record incomplete and explain it in `note`.

Each occurrence has only a `pieces` list of one or more `[start, end]` pairs. These are half-open, zero-based Unicode character offsets into the exact `text`, not bytes or UTF-16 code units. Offsets must be integers, with `0 <= start < end <= len(text)`. Within an occurrence, pieces are ordered and non-overlapping; gaps permit discontinuous occurrences. Duplicate occurrences are invalid. Different occurrences may overlap, but each is counted and scored separately. Mark only the parts identifying the occurrence, following the feature's conventions, rather than surrounding context.

Manual annotations cover the whole supplied text, independently of parser tokenization. A manual rule can be evaluated without a parser. A rule using its results also needs a complete annotation for that same text, whether the reference appears under `match` or `unless`, even if another pattern returns no candidates. This requirement propagates through nested references. Automatic patterns in such a rule still run sentence by sentence.

Catalogue examples are evaluation targets, not manual detection results. Do not copy their marked pieces into a manual record to manufacture an evaluation. Human results must be collected separately; reports should distinguish them from parser-derived results and from the gold annotations used for scoring.

### 5.6 Tregex

A constituency tree groups the tokens of one sentence into labelled phrases. A Tregex pattern searches every node of the supplied tree. The following pattern finds a present participle modifying a noun.

```yaml
tagsets: {constituency: penn}
match:
  - tregex: |
      NP <1 NP <2 (VP <1 VBG=anchor)
```

In *the person carrying a lantern*, the outer NP has an NP as its first child and a VP as its second. The first child of the VP is the POS node above *carrying*. The matching NP supplies the context and *carrying* is the anchor.

CLEF uses the following subset of [Stanford Tregex](https://nlp.stanford.edu/nlp/javadoc/javanlp/edu/stanford/nlp/trees/tregex/TregexPattern.html).

| Syntax | Meaning |
|---|---|
| `NP`, `VBG` | Match the exact, case-sensitive node label. |
| `__` | Match a node with any label. |
| `/regex/` | Search the node label with a regular expression. Use `^` and `$` for a whole-label test. |
| `A <1 B`, `A <2 B` | The first or second immediate child of A matches B. Child positions start at one and include punctuation. |
| `A <<<2 B` | The second terminal word under A matches B. Both indexed operators accept any positive integer. |
| `A <1 B <2 (C <1 D)` | Both outer conditions apply to A. Parentheses place the inner condition on C. |
| `A $-- B` | B is any earlier sister of A. Both nodes have the same parent. |
| `A $+ B` | B is the sister immediately to the right of A. |
| `NP=left` | Bind the name `left` to this NP node for the rest of the match. |
| `=left`, `~left` | In a later condition, `=left` requires the same node. `~left` requires the same full label. |
| `A !$-- B` | No earlier sister of A matches B, including any conditions in parentheses on B. |
| `!/regex/` | Match a node whose label fails the regular expression. |
| `=anchor` | Give exactly one node the name `anchor`. It must match a word leaf or the POS node directly above a single leaf. |

For example, `CC=anchor $-- /^(N|V)/=left $+ ~left` looks for a coordinator with an earlier sister whose label starts with N or V. The sister immediately to the right must have the same full label. In `NN CC NNS`, both labels start with N, but the labels differ. In `NP CC NP`, the two distinct NP nodes satisfy the test.

The MFTE coordination rules also check what comes between the earlier sister and CC. This simplified example allows only commas between the left S and CC.

```yaml
tagsets: {constituency: penn}
match:
  - tregex: >-
      CC=anchor $-- S=left $+ S
      !$-- (!/^,$/ $-- =left)
```

The last line rules out any intervening sister whose label differs from a comma. Both `S CC S` and `S , CC S` match. In `S RB CC S`, the RB breaks the pattern. In `S CC , S`, the comma breaks the immediate adjacency required by `$+ S` in this example. The catalogue’s two MFTE rules use the punctuation handling described below.

Keep each Tregex pattern on one line after YAML decoding. To wrap a long pattern in the file, use `>-` and indent the lines equally as above. Stanford Tregex can stop at a literal line break and silently omit the remaining conditions.

Names other than `anchor` provide context only. Bind each name once, before referring to it, and outside negated relations. Try each eligible sister with its own bindings. The span still comes from the root of the pattern, so a pattern rooted at `CC=anchor` has a one-token span even when it tests neighbouring phrases.

Supply one ordered tree per sentence. Its terminal words must align one-to-one, in order, with the supplied tokens. Use token positions for this alignment, including when a word or phrase occurs twice. Decode Penn bracket escapes when aligning them to literal brackets in the text. A missing tree or incompatible label scheme makes the rule unavailable for that input. An invalid alignment is an input error. A valid tree with no matching anchor gives a count of zero. These conditions also apply to exclusions and referenced rules.

#### MFTE participles

The four MFTE rules for present and past participle clauses and WHIZ deletions use `projection: mfte-participle`. Each requires a Penn tree and the `xpos: mfte-pre-constituency` layer of primary tags immediately before constituency tagging. All four must declare the projection. Projected rules cannot be used under `use`.

1. Each Tregex pattern binds the subtree whose words MFTE searches for as `=lookup`, and the word within it as `=anchor`. Use the ROOT for a participle clause and the VP or conjunct for a relative. The anchor must be inside the lookup subtree.
2. Find the first exact occurrence of the subtree’s leaves in MFTE’s intermediate word stream. Compare case-sensitive forms up to the first underscore with the literal tree leaves, including any Penn bracket escapes. Search all sentences in document order. MFTE pads each sentence before searching. A match can begin at the first word and cannot straddle a sentence boundary.
3. At the first copy, use the anchor’s word offset inside the subtree. Test the rule’s single CQL exclusion there, using the intermediate tag. Do not retry later copies on a failed tag test. For a VP beginning with ADVP and VBN the offset is one, regardless of the length of the ADVP.
4. Count final tags. Repeated replacements of the same prefix can create a composite tag such as `VBGRelRel`, which contributes no `VBGRel`. The NP adjective pass also prevents a participle count. For each NP with no direct VP child, locate the NP in the same way. MFTE uses the child index of the first direct VBN and the first direct VBG as word offsets, replacing a matching prefix there with an adjective tag.

Keep the original sentence and character offsets of the located word. For example, in *Kim was waiting, but the people waiting left*, the one-word VP *waiting* is found first on a word tagged PROG. Neither copy receives VBGRel.

#### MFTE coordination

The other projection is `mfte-coordination`. It applies jointly to `phrasal-coordination/mfte` and `independent-clause-coordination/mfte`. Both rules must declare it, each with a single Penn Tregex pattern and no `unless`. Evaluate both even when requesting just one. Projected rules cannot appear under `use`.

1. For sister relations, skip children whose label is a substring of Python’s `string.punctuation`, as in MFTE 1.6.0.2. Keep the original trees and token stream intact.
2. Visit sentences in document order, parents in preorder and their candidate CC children from left to right. Take the leaves of CC followed by all leaves of its next non-skipped sister.
3. Find the first contiguous occurrence of these words in the whole document, comparing forms case-sensitively. For source reproduction use the intermediate word stream immediately before constituency tagging. MFTE reads each tagged word up to its first underscore, so `_QUAN` contributes an empty form. Keep the original words for tree alignment and span offsets. On plain Penn annotations use the supplied forms. As with participles, a match can begin at the first word and must fit within one sentence. If the sequence is absent, write nothing.
4. Write the candidate’s tag at the start of that occurrence, replacing any earlier coordination tag there. The final positions of each tag are the anchors for that rule. Start afresh for each document.

The two MFTE section O rules use only the tree. MFTE identifies the coordinator from the tree’s `CC` label and replaces its primary tag without testing which word-level tag survived.

### 5.7 Document subtraction

Some tools adjust an occurrence count without assigning the adjustment to individual words. For example, `wh-clauses/pybiber` counts candidates and subtracts the totals of two other rules.

```yaml
match:
  - cql: '[upos="VERB"] @[xpos="W.*" & form!="which"]'
subtract:
  - use: wh-subject-relatives/pybiber
  - use: wh-object-relatives/pybiber
```

Use a nonempty list of distinct `use` references. The candidate patterns and the referenced rules must use CQL. A referenced rule may use CQL exclusions. A rule declaring `subtract` cannot also declare `unless` or `projection`, and cannot be referenced by `use`.

For this calculation only, concatenate sentences in their supplied order within one document, retaining punctuation. Evaluate the candidates and each referenced rule independently on that token sequence, so lookback can cross sentence boundaries. Count distinct anchors within each term. Deduct each term’s total once, even when its anchors lie elsewhere or overlap another term’s anchors. Return `max(0, candidates − sum of deductions)`. Start afresh in the next document.

This is a count-only result. Candidate positions may be inspected separately. They do not establish which occurrences contribute to the adjusted count, so do not score them as final detections.

## 6. Lexicons

Keep small grammatical inventories, such as `have|has|had|having` and personal-pronoun paradigms, and alternatives specific to one pattern inline. Put named lexical inventories in lexicon files, especially when they are long or reused. Biber's adverbial lists, MAT's indefinite-pronoun list and MFTE's stative-verb and hedge lists are examples.

A lexicon is a plain-text file with one entry per line:

```
# title: Verb forms that MFTE’s v_stative list treats as stative
# from: mfte
# match: form
appear
appears
```

Comment lines of the form `# key: value` before the first entry are metadata. `title` says what the list is, `from` gives the citation key of its source, and `match` says which attribute the entries are (`form` or `lemma`). Entries are literal strings, never regular expressions. A standalone `$origin/name` reference compares the whole attribute exactly, or ignoring case with `%c`. Inside a quoted CQL regular expression, `${origin/name}` supplies escaped literal alternatives; the surrounding expression determines where they can match.

A list taken from a publication or tool lives at `lexicons/<origin>/<name>.txt`, where the origin is the source's citation key, and is referred to as `$origin/name`. Lists compiled for CLEF use the catalogue’s own citation key, `clef`.

## 7. Examples

Catalogue examples illustrate a feature on linguistic input. For example, *I thought so* illustrates a private verb. A hand-built test with `form="thought"` and `xpos="VBD"` also exercises a valid CLEF rule condition. When evaluating a parser, keep its actual output, including unexpected analyses.

A source-tool diagnostic probes an implementation detail outside the rule’s input model. For example, give MAT the literal form `think_VBD` tagged `NN` and it can read the embedded `_V` as a verb tag. A CLEF implementation reads the noun tag from `xpos`. Keep such diagnostics in validation and report them separately. The distinction depends on the behaviour being tested, regardless of who supplied the sentence or its annotations.

### 7.1 Occurrence examples (examples.txt)

Examples show what the feature is. They are its test cases, the guidance for annotators, and the evidence for how well each rule works.

```
The teacher [looked] at the class and [smiled].
He has written three letters today.
    "written" is a past participle (VBN), not a past-tense form.
You {had} better go.
    HAD BETTER is treated as a modal (see Conventions).
I[?'d] read it.
    HAD or WOULD? Unresolved without more context.

@from le_foll_2024
It [fell] and [broke].
```

| Syntax | Meaning |
|---|---|
| `[…]` | one **occurrence** of the feature, represented by one contiguous piece |
| `[…]₁ … […]₁` | separate pieces of the same occurrence |
| `[?…]` | an **unresolved** case: neither required nor forbidden |
| `{…}` | a **distractor**: it looks like the feature but isn’t |
| no `[…]` or `[?…]` annotations on a line | a **negative** example, with no occurrences; it may contain distractors |
| an indented line | a **note** on the example above |
| `# …` at the start of a line | a comment |
| `@from key` | the examples below, up to the next blank line, come from the work `key` |

An unlabelled pair of square brackets marks one occurrence. To mark separate pieces of the same occurrence, put the same positive integer, written in subscript, immediately after each closing bracket. Labels apply only within one example line. For perfect aspect:

```
She [has been working].
She [has]₁, as {expected}, [left]₁.
[Has]₁ she [been working]₁?
She [has left], and he [has stayed].
```

The first three examples each contain one occurrence; the fourth contains two. A label may also group unresolved pieces (`[?…]₁ … [?…]₁`) or distractor pieces (`{…}₁ … {…}₁`). All pieces sharing a label must have the same status: definite, unresolved or distractor. Unlabelled annotations each stand alone.

Mark the parts of the construction on which a correct detection may be anchored. Different rules may identify the same occurrence through different pieces. Leave intervening context outside the marked pieces: in the examples above, neither *as expected* nor the subject *she* is part of the perfect occurrence. Each feature’s conventions explain which parts may be marked.

To recover the text passed to a rule, remove the annotation brackets, the `?` markers introducing unresolved pieces, and the subscript labels. Preserve the enclosed text and all other characters, including whitespace and punctuation. For example, `She['s left].` becomes `She's left.`. The marked pieces retain their character positions in this underlying text.

Evaluate each rule separately, after exclusions and the merging of candidates with the same anchor described in section 4. A detection can match an annotated occurrence when its anchor token, or any of its manual detection pieces, overlaps at least one of that occurrence’s marked pieces in character positions. Its surrounding span plays no part in scoring.

1. Pair detections with definite annotated occurrences, matching as many occurrences as possible. Each detection and each occurrence may be paired only once. Each pair is a true positive. Among equally large pairings, maximise the number of paired detections whose detection pieces do not overlap unresolved pieces.
2. Each unpaired definite occurrence is a false negative.
3. An unpaired detection overlapping an unresolved piece is not scored.
4. Every other unpaired detection is a false positive. If its detection overlaps a distractor piece, it is a known false positive.

A manual detection with several pieces enters the pairing once, as one detection. Finding several pieces of one gold occurrence through separate detections does not earn several true positives. For example, separate detections anchored on *has* and *left* in the second example give one true positive and one false positive. A detection anchored on *left* is not penalised merely because its surrounding span includes the distractor *expected*.

Examples describe the **feature**, not a particular rule. When a rule fails an example, the failure is evidence of where that rule falls short. Notes say why an example is tricky, not what the feature is.

### 7.2 Text-measure examples (examples.yaml)

Each entry in the `examples` list supplies one independent text. The required `text` field contains the original string, including punctuation. The required `expected` field holds a finite number in the feature’s unit or an explicit YAML `null` when the measure is undefined for that text. An optional `note` can show the arithmetic.

All rules share the feature’s expected value. For example, the type/token ratio examples use MATTR-400. A faithful implementation of Biber’s first-400 rule can give a different value on a longer text. The example note can explain both calculations.

```yaml
examples:
  - text: "We sing, and we sing."
    expected: 3
    note: The five words contain 15 letters in total.
  - text: ""
    expected: null
    note: There are no words to average.
```

Evaluate each rule once per text. Compare the rule’s numerical estimate with the feature target before rounding for display, allowing an absolute difference of at most `1e-9`. Rounding prescribed by a rule is part of its calculation. When a rule approximates the target using a different length convention, label both units. When reporting raw source output, show any conversion to the feature scale explicitly. An expected `null` agrees only with an explicitly unavailable result. A missing input, missing result or execution error is a validation failure. Zero is a numeric value. These examples are scored per text without occurrence annotations or anchor pairing.

## 8. references.bib

A BibTeX file. Every citation key used anywhere in the catalogue (`[@key]` in Markdown, `from:` in rules, `@from` in examples) must be defined here. Fields that are not known are left out rather than guessed.
