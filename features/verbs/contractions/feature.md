---
tags: [contraction, biber-1988]
unit: contraction
---
# Contractions

Reduced grammatical forms such as the auxiliary in *we’ve arrived* and the negator in *couldn’t*.

## Conventions

- Mark the reduced part of the word. *She’ll say it isn’t ready* contains two contractions, ’LL and N’T.
- Include contracted verbs with a noun host. In *the pilot’s landed*, ’S stands for HAS. In *the pilot’s a local*, it stands for IS.
- Exclude possessive endings, uncontracted auxiliaries and apostrophes inside lexical items such as *o’clock*.
- Exclude poetic reductions of *over* and *never*. In *we've ne'er been there*, mark only *'ve*.

## Notes

Feature 59 in section N of [@biber_1988, p. 243]. Biber counts contractions on pronouns, negative contractions on auxiliaries, and ’S on nouns in specified right-hand contexts. This last test distinguishes *the pilot’s ready.* from *the pilot’s ready meal*. It can miss *the pilot’s ready now* because the adjective is followed by another word.

CLEF counts reduced auxiliaries, negative contractions and the reduction of US in *let’s*. Both parsers use the same rule. It accepts straight and curly apostrophes and looks at the words after an ambiguous ’S. In *the guard’s very quiet today*, the adjective describes the guard. In *the guard’s very quiet dog*, it modifies DOG. A possessive tag on ’S alone cannot settle the distinction.

In *I’d’ve helped*, ’D and ’VE count separately. A parser can keep a contraction attached to its host, as in *the pilot’ll call*. The whole token then supplies one anchor. Two reductions left in a single token can only be counted once.

MAT 1.3.2 reports CONT. Its tagging pass requires a straight apostrophe. It uses the verb tag on *'s*, the earlier negation tag on *n't*, and a spelling test for *'ll* and *'d*. The last test can count a name such as *O'Donnell*. [@mat]

Pybiber counts a straight apostrophe on a token tagged as a verb or modal, or a token ending in *n't*. Thus *'s* tagged POS in *the pilot's ready meal* is excluded. Its raw-text parser converts curly apostrophes to straight ones. On supplied tokens, `f_59_contractions` distinguishes *can't* from *can’t*. [@pybiber]

MFTE 1.6.0.2 reports `CONT` [@mfte]. On supplied tokens, both *n't* and *n’t* receive the negation tag `XX0`, but only the straight-apostrophe form counts as a contraction. MFTE also accepts *nt* tagged RB. Its raw-text preprocessing rewrites some forms before tagging. For example, it splits *won’t* into *wo* and *n't*. The reconstruction uses the tokens as supplied.

MFTE looks for filled pauses before counting contractions. The apostrophe in *o'er* gives ER a word boundary. Even if a parser tags the whole word as a verb, MFTE replaces that tag with `FPUH`, so *o'er* fails the verb test for `CONT`. The same happens in *ne'er*.
