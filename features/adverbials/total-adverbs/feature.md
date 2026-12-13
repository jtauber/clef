---
tags: [adverb, biber-1988]
unit: adverb word
---
# Total adverbs

Adverb words left after setting aside uses counted as hedges, amplifiers, downtoners, place adverbials or time adverbials. Manner adverbs such as *quietly* and sentence adverbs such as *fortunately* are typical examples.

## Conventions

- Mark each qualifying adverb word, including forms without *-ly* such as *well* in *she sings well*.
- Set aside the words making up a counted hedge such as *more or less*. Count an independent adverb modifying the hedge or the rest of the clause if it qualifies.
- Distinguish functions. In *work hard* the adverb counts, whereas in *hard work* the adjective does not. An adjective, noun or verb ending in *-ly* remains outside the feature.
- Exclude adverbial phrases headed by a preposition or noun. An emphatic use alone does not remove a word from the adverb count.

## Notes

Feature 42 in section I2 of [@biber_1988, p. 238]. Despite its name, this is a residual count. Biber accepts dictionary adverbs and words of six or more letters ending in *-ly*. The reconstruction approximates the unavailable dictionary with Penn adverb tags. It uses the two section B rules and the section K rules for nos. 46–48 for the exclusions. A multiword hedge excludes eligible adverbs on any of its component words. The printed entry lists amplifiers twice. It supplies no separate emphatic exclusion.

The contextual rules count adverbs in adverbial roles, including interrogative *why* and manner *well*. They reuse CLEF’s contextual rules for place, time, downtoners, hedges and amplifiers. In *she answered mildly*, MILDLY counts here. In *mildly spicy*, it counts as a downtoner. ONLY counts here in *only the warden may enter* and as a downtoner in *only two coins*.

ALTOGETHER counts here when it gives a total or introduces a summary. In *the signal disappeared altogether*, it counts as an amplifier. In *my very first visit*, VERY emphasises order and counts here. In *the very key I needed*, it identifies the key and falls outside both features.

In *the machines run more or less smoothly*, the hedge leaves only SMOOTHLY to count. In *does she drive more or less carefully than you?*, MORE and LESS are comparative adverbs. Both count alongside CAREFULLY.

The rules also exclude quoted mentions such as *the word “hardly”* and common frequency words such as *often*. In *she often sings surprisingly well*, both *surprisingly* and *well* count.

MAT 1.3.2 counts surviving RB tags, including RBR, RBS and WRB folded into RB [@mat]. It counts *often* tagged RB and can count interrogative *why* tagged WRB. It removes *really* as an emphatic. A noun such as *family* receives no adverb count from its spelling alone.

Pybiber counts Penn adverb tags, including WRB, before any distinction by function [@pybiber]. In *Why did they leave early?*, it counts both WHY and EARLY. The catalogue marks EARLY as a time adverbial and sets it aside for this feature.

MFTE counts the basic RB tag. In *they arrived at about six*, ABOUT is retagged HDG before a numeral. In *at about noon*, a secondary HDG can coexist with RB. The narrower extended column RBother excludes adverbs that receive a secondary classification. [@mfte]

MFTE assigns the discourse-marker tag DMA to COURSE in *Of course, I agree*. It leaves OF unchanged. With both words tagged RB, only OF counts as an adverb. With OF tagged IN and COURSE tagged NN, neither word counts. [@mfte]

In *Both crews sing well* and *Both crews sing the anthem well*, WELL modifies SING. MFTE checks the tokens on either side of WELL. With a full stop following in both sentences, it keeps RB after the verb SING and assigns the discourse-marker tag DMA after the noun ANTHEM. Only the first WELL enters its adverb count. [@mfte]

MFTE retags NEITHER and NOR as negators (XX0). In *no easier*, the adjective also makes NO a negator. In *no less demanding*, the comparative adverb LESS allows NO to retain its input tag. MFTE counts both words when NO is tagged RB and only LESS when NO is tagged DT. [@mfte]

MFTE retags RATHER as a coordinator (CC) after OR. It also assigns CC to RATHER, ELSE and ALTOGETHER after a punctuation tag. In *I was—well—rather surprised*, the tag on the second dash triggers this rule even though RATHER modifies SURPRISED. In *you must hurry or else we will miss the bus*, ELSE keeps its RB tag and counts as an adverb. [@mfte]
