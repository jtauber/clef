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

## Notes

Feature 59 in section N of [@biber_1988, p. 243]. Biber counts contractions on pronouns, negative contractions on auxiliaries, and ’S on nouns in specified right-hand contexts. This last test distinguishes *the pilot’s ready.* from *the pilot’s ready meal*. It can miss *the pilot’s ready now* because the adjective is followed by another word.

MAT 1.3.2 reports CONT. Its tagging pass requires a straight apostrophe. It uses the verb tag on *'s*, the earlier negation tag on *n't*, and a spelling test for *'ll* and *'d*. The last test can count a name such as *O'Donnell*. [@mat]

Pybiber counts a straight apostrophe on a token tagged as a verb or modal, or a token ending in *n't*. Thus *'s* tagged POS in *the pilot's ready meal* is excluded. Its raw-text parser converts curly apostrophes to straight ones. On supplied tokens, `f_59_contractions` distinguishes *can't* from *can’t*. [@pybiber]

MFTE 1.6.0.2 reports `CONT` [@mfte]. On supplied tokens, both *n't* and *n’t* receive the negation tag `XX0`, but only the straight-apostrophe form counts as a contraction. MFTE also accepts *nt* tagged RB. Its raw-text preprocessing rewrites some forms before tagging. For example, it splits *won’t* into *wo* and *n't*. The reconstruction uses the tokens as supplied.
