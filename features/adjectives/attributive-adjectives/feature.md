---
tags: [adjective, biber-1988]
unit: adjective word
---
# Attributive adjectives

Adjectives modifying a noun inside its noun phrase, as *small* and *wooden* do in *a small wooden box*.

## Conventions

- Count each adjective word once. Include coordinated modifiers, comparative and superlative forms, and adjectival participle forms.
- Include postpositive noun modifiers such as *elect* in *the president elect*.
- Exclude noun modifiers such as *stone* in *a stone wall*, verbal participles heading reduced relative clauses, and adjectives acting as complements of a verb.

## Notes

Feature 40 in section I2 of [@biber_1988, pp. 237–238]. Biber first gives an adjective followed by an adjective or noun, then includes every adjective left over after his predicative test. An adjective in *she seems tired* can therefore fall into his attributive count. Biber checked participle forms for adjectival function by hand [@biber_1988, pp. 216–217, 233]. The examples mark noun modifiers according to their function.

The contextual rules look for an adjectival modifier of a noun or pronoun, including one coordinated with another such modifier. Both parsers attach *useful* to *something* in *we need something useful*. They attach it to the verb in *they found the map useful*, where it predicates a property of the map. A postpositive modifier can be missed when the parser gives it another role, as both do with *elect* in the catalogue example.

MAT 1.3.2 counts the JJ tags left after predicative and lexical retagging, folding surviving JJR and JJS into JJ [@mat]. It can therefore count *quiet* in *the room seems quiet*. The rule uses the supplied tags for participle forms.

Pybiber uses the following tokens to classify an adjective [@pybiber]. In *historic Rome*, a following PROPN leaves HISTORIC out. In *the water looked cold, clear and still*, the comma and following adjective bring COLD into the attributive count even though it describes the water after LOOKED. The same token also meets pybiber’s predicative test.

MFTE counts JJAT in its basic output. A following noun can establish the first JJAT in a coordinated list, and a later pass can extend that classification across AND or a comma. In *they are careful drivers*, CAREFUL initially qualifies but receives JJPR after main-verb ARE. [@mfte]

In *they have known each other for years*, EACH OTHER is a reciprocal pronoun. MFTE assigns OTHER the tag QUPR. In *they have known the other crew for years*, OTHER modifies CREW and receives JJAT. [@mfte]

In *the second attempt was no easier*, SECOND modifies ATTEMPT and EASIER describes the attempt after WAS. MFTE retags NO as a negator (XX0) before checking EASIER, so an input determiner tag on NO cannot make EASIER attributive. In *it took no special effort*, the following noun EFFORT makes SPECIAL attributive. [@mfte]

In *Most people agreed*, both parsers tag MOST as a superlative adjective (JJS). MFTE sees the following noun PEOPLE and retags MOST as a quantifier (QUAN) before it counts attributive adjectives. [@mfte]
