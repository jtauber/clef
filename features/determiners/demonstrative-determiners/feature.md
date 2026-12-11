---
tags: [determiner, deixis, biber-1988]
unit: demonstrative determiner
---
# Demonstratives

A use of THIS, THAT, THESE or THOSE to specify the referent of a noun phrase, as in *this letter* or *those two houses*.

## Conventions

- Mark the demonstrative word. An adjective, numeral or other modifier can intervene before the noun.
- Keep standalone uses such as *That is mine* with demonstrative pronouns (no. 10).
- Exclude relative, complementizer and subordinating THAT. Degree uses such as *not that cold* also lack a determined noun phrase.

## Notes

Biber calls feature 51 “demonstratives” and defines its count by subtraction [@biber_1988, p. 241]. The reconstruction uses the catalogue’s no. 10 rule for pronouns and Penn tags for the other THAT exclusions. Its residual count can admit a degree use or a pronoun missed by no. 10.

MAT counts DEMO on forms of THIS, THAT, THESE and THOSE left over after its demonstrative-pronoun, THAT-clause and multiword retagging. It can count the standalone THOSE in unpunctuated *I prefer those*. The same word followed by a full stop receives DEMP [@mat].

Pybiber counts THIS, THAT, THESE or THOSE when its dependency label is exactly `det`. In *that book is mine*, it can count THAT directly, without subtracting other uses of the same word [@pybiber].
