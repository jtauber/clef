---
tags: [pro-verb, biber-1988]
unit: pro-verb form
---
# Pro-verb do

Forms of *do* used in place of an action or predicate understood from context, as in *Lee sings and Kim does too* or *she promised to leave and did so*.

## Conventions

- Finite and non-finite forms count: *do*, *does*, *did*, *doing* and *done*.
- *Do so*, *do it*, *do that* and *do the same* count when they refer to an action understood from the text or situation. Mark only the form of *do*, not its complement.
- Substitution in short answers, comparisons and elliptical statements counts: *yes, I did*, *more than I do*, *so do I*. This includes uses analysed grammatically as auxiliary ellipsis.
- Negative substitution counts: *Lee walks to work, but I don't*. Mark only the verbal part of a contraction: *[do]n't*, *[does]n’t*, *[did]n't*.
- Auxiliary *do* used for negation or emphasis with an expressed verb does not count: *I do not know*, *I do know*.
- Question-forming *do* and question tags do not count, including an elliptical question such as *did you?*. A pro-verb inside a question can still count: *did you do it?* has one occurrence, on the second *do*.
- Ordinary lexical uses do not count when *do* has a specified meaning rather than standing in for an understood action: *do the accounts*, *do the washing up*.
- Noun uses, adjectival *done* meaning finished, and mentions of word forms do not count.

## Notes

Feature 12 in [@biber_1988, p. 226]. CLEF distinguishes verbal substitution from ordinary lexical *do* and from question-forming auxiliaries. Biber's local exclusions only partly capture those distinctions.

Both contextual rules exclude DO identified by `emphatics/contextual` (no. 49). This covers *she does like tea* even when the parser takes DOES as the main verb. In *we do do that*, only the first DO supplies emphasis. The second DO remains eligible as a pro-verb.

The contextual rules use predicate roles to retain substitution and auxiliary ellipsis while rejecting auxiliary DO attached to an expressed verb. Object and complement checks reject many lexical uses; a separate word-order check rejects simple inverted elliptical questions and question tags while retaining *so/neither do I*. UD and spaCy variants use their own dependency labels. These rules do not recover antecedents or determine word sense: intransitive lexical DO and adjectival DONE parsed as a verb can overcount. Incorrect complement attachment can suppress genuine substitution, and complex inversion can escape the question check.

The biber rule matches the source's DO forms. It excludes a DO candidate when a verb follows with at most one intervening adverb, or when an ALL-P punctuation mark or WHP word immediately precedes it. It uses Penn tags as approximations to the source's verb and adverb categories. Split and fused negative contractions are supported; a separated *n't* is treated as part of the listed negative DO form.

The tone-unit exclusion is omitted because the current format has no tone-unit annotations. Preceding punctuation in another sentence is also unavailable to a pattern. Initial questions can therefore be overcounted, while genuine substitution after a comma or *who* can be missed. The rule does not recover the action referred to, distinguish lexical *do*, or reject nominal and adjectival homographs.

MAT's exclusions differ from Biber's: it rejects DO if any of the next three tokens is still verb-tagged, either of the next two is still RB-tagged, the next is a negator, or the preceding token is punctuation or any listed WH word. These are independent exclusions, so genuine substitution such as *does too* can be missed. Its five-form inventory has no fused negative contractions. The MAT reconstruction preserves these tests and selected basic retagging, including the three-token lookahead across sentences and the final-token lookup at document start.

Pybiber's token test requires lemma *do* and a dependency label without the case-sensitive substring *aux*. It adds no POS or surface-form filter, so lexical DO can count and auxiliary ellipsis can be missed. The reconstruction follows that predicate. Pybiber 0.3.1 with Polars 1.44.2 can nevertheless return zero for a document containing qualifying DO but no auxiliary HAVE because of its document-ID join. That document-level counting bug remains a documented reconstruction difference; corrected counts must be distinguished from original output [@pybiber].

MFTE explicitly replaces pro-verb DO with auxiliary DO (DOAUX), which detects a different category. C3 is therefore unsupported for MFTE: no `mfte` rule is provided, and DOAUX must not be treated as equivalent pro-verb output or as zero detections [@mfte].
