---
tags: [preposition, biber-1988]
unit: prepositional phrase
---
# Prepositional phrases

Phrases headed by a preposition that expresses a relation to a complement, as in *on the shelf*, *after lunch* or *with both hands*.

## Conventions

- Mark the preposition. Include a stranded preposition when its complement is understood from elsewhere in the clause, as in *which shelf did you put it on?*
- Count each head once. *The key to the door of the shed* contains two phrases. A single head with coordinated complements counts once.
- Treat a complex preposition such as *out of* as one head and mark the whole expression.
- Exclude infinitival *to*, particles in phrasal verbs, and subordinators introducing finite clauses.

## Notes

Feature 39 in section I1 of [@biber_1988, pp. 236–237]. Biber lists 41 single-word forms, omitting words with another primary function. His list includes *during* but omits *after*, even in *after lunch*. Table II.1 distinguishes prepositional *to* from infinitival *to* [@biber_1988, p. 219]. The rule uses Biber’s infinitive pattern to reproduce that distinction. Other listed words are matched by spelling, so the two words of *out of* can produce two detections.

The contextual rules count the preposition in an agent phrase such as *by Kim* and distinguish *to us* from *to sign*. UD usually attaches the preposition to its complement as a case marker. In spaCy the preposition usually takes the complement as its dependent. Both rules count *out of the boat* once and *from under the bridge* twice. Both reuse the [stranded-preposition rules](../stranded-prepositions/feature.md). In *which shelf did you take the radio off?*, Stanza analyses SHELF as an oblique and spaCy attaches it to TAKE as an adverbial noun. Both rules recover OFF from the WH phrase attached to TAKE. In *which light did you switch off?*, LIGHT is the direct object and OFF is a particle.

MAT 1.3.2 counts the final PIN tag [@mat]. Its inventory and TO correction admit *to Kim* when the next tag is NNP. The conjunct pass removes IN in *in particular*. A stranded PIN can retain its place in this count alongside a separate stranded-preposition marker.

Pybiber counts tokens with spaCy’s dependency label `prep` [@pybiber]. This admits AFTER in *after lunch*. It can miss a genuine preposition, as when spaCy assigns `agent` to BY in *the gate was repaired by Kim*.

MFTE’s basic IN count includes both occurrences of TO in *they sent it to us to sign*. DESPITE in *despite their objections* receives CONC. Extended INother excludes some prepositions marked for stance. [@mfte]

In *we chatted about most of the entries*, ABOUT introduces the topic. MFTE assigns QUAN to MOST, then treats ABOUT as a hedge and drops it from the preposition count. In *at about noon*, MFTE adds a secondary hedge tag to ABOUT and keeps its input tag. If that tag is IN, MFTE counts both AT and ABOUT. In *at about six*, the number causes MFTE to replace the input tag on ABOUT, so only AT counts. In both time expressions the catalogue marks AT alone.
