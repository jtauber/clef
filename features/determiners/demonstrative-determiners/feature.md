---
tags: [determiner, deixis, biber-1988]
unit: demonstrative determiner
---
# Demonstratives

A use of THIS, THAT, THESE or THOSE to specify the referent of a noun phrase, as in *this letter* or *those two houses*.

## Conventions

- Mark the demonstrative word. An adjective, numeral or other modifier can intervene before the noun.
- Count the demonstrative before a substitute such as ONE or ONES and before a numeral heading the phrase. In *I chose these two*, THESE determines TWO.
- Keep standalone uses such as *I chose these* with [demonstrative pronouns](../../pronouns/demonstrative-pronouns/feature.md) (no. 10). A pronoun can itself have a modifier, as in *those waiting outside*. In *those waiting passengers*, THOSE determines PASSENGERS.
- Exclude relative, complementizer and subordinating THAT. In *the key that fits that lock*, the first THAT introduces a relative clause and the second determines LOCK.
- Exclude degree uses. In *this cold* describing a temperature and *that many books*, the demonstrative modifies COLD or MANY. In *this cold weather*, THIS determines WEATHER.
- Exclude mentions of words or phrases. Count a determiner in quoted speech as usual.

## Notes

CLEF’s contextual rules look for a demonstrative attached to a noun or numeral. This allows several intervening modifiers, as in *those rather oddly shaped stones*. An adjacent noun or numeral can also supply evidence when the parser attaches the determiner to a more distant word. Each rule excludes the demonstrative pronouns identified by the corresponding section C rule. In *that kind of surprised me*, THAT is the subject of SURPRISED. In *that kind of thing happens*, THAT determines KIND.

In *this key fits that lock*, spaCy can read FITS as a plural noun and THAT as the subject of the verb LOCK. The singular THIS conflicts with the plural reading of FITS. The rules use this disagreement to recover the second determiner when the parser also treats a possible subject noun as a modifier of FITS. The same test leaves relative THAT alone in *we sell locks that work*.

Both parsers can misread a determiner as a clause marker. Stanza does so in *I believe that book is mine* and spaCy in *I think that door is locked*. A singular noun tag alone cannot settle the question. In *I know that water freezes*, WATER can stand alone as the subject. In *I think that work is important*, either reading is possible.

Biber calls feature 51 “demonstratives” and defines its count by subtraction [@biber_1988, p. 241]. The reconstruction uses the catalogue’s no. 10 rule for pronouns and Penn tags for the other THAT exclusions. Its residual count can admit a degree use or a pronoun missed by no. 10.

MAT counts DEMO on forms of THIS, THAT, THESE and THOSE left over after its demonstrative-pronoun, THAT-clause and multiword retagging. It can count the standalone THOSE in unpunctuated *I prefer those*. The same word followed by a full stop receives DEMP [@mat].

Pybiber counts THIS, THAT, THESE or THOSE when its dependency label is exactly `det`. In *that book is mine*, it can count THAT directly, without subtracting other uses of the same word [@pybiber].

Demonstrative determiners are unsupported as a separate MFTE 1.6.0.2 count. Its `DEMO` includes both THIS in *this letter* and THIS in *this is mine* when tagged DT. Its broader determiner column `DT` also gives no determiner-only demonstrative count. CLEF reconstructs the shared `DEMO` output under [demonstrative pronouns](../../pronouns/demonstrative-pronouns/feature.md). [@mfte]
