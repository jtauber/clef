---
tags: [tense, biber-1988]
unit: finite verb form
---
# Past tense

Finite verbs in past tense form.

## Conventions

- Irrealis *were* counts: *if I were rich*.
- Contracted *'d* counts when it is HAD (*she'd left*), not when it is WOULD (*she'd leave*).
- Modal auxiliaries (*would*, *could*, *might*, *should*) do not count, though they are historically past forms.
- *had* in *had better* is treated as a modal auxiliary and does not count.
- Past time reference is neither necessary nor sufficient.

## Notes

[@biber_1988, p. 223] defines past tense through his tagger (described on pp. 214–215): any past-tense form in its dictionary, plus any word it could not otherwise identify that is longer than six letters and ends in *-ed*. He then checked the past forms by hand, separating those that function as past participles from those that function as past tense.

The default `xpos` rule counts VBD. It can miss contracted HAD and counts *had* in *had better*. Both MFTE and the CLEF `contextual` rule use surrounding words to identify likely participles. The contextual rule can recover HAD in *she’d left*, but it also drops finite verbs across clause boundaries, such as *signed* in *everyone who was there signed the card*. Its exclusion of HAVE and NEED before *to* also removes genuine past forms in *she had to leave* and *she needed to leave*. The default keeps all three.

In *yesterday he let me in* and *yesterday she let me in*, both instances of *let* count. MFTE treats the first as an imperative because its filled-pause rule has already changed the tag on *he*. The pronoun tag on *she* still blocks the imperative correction.

In *yesterday the floorboards underfoot made a noise*, Stanza tags two consecutive words as VBD. MFTE changes the tag on *underfoot* to PLACE and keeps VBD on *made*. The reconstruction uses `place-adverbials/mfte` to exclude just the first word.

In *the board granted the request*, *the board, however, granted the request* and *the board granted that request*, *granted* is a past-tense verb. MFTE counts it only in the first sentence. The preceding comma in the second and the following *that* in the third trigger its concessive rule. The contextual rule counts all three.

In *she had to leave* and *she had to*, HAD counts as past tense. MFTE treats HAD as a necessity modal in the first sentence. In the second, the full stop after *to* makes MFTE retag TO as IN before testing for a modal, so it counts HAD. This also applies to NEEDED.

The MFTE reconstruction excludes the participles detected by `perfect-aspect/mfte`. In *they had not all disappeared*, that leaves *had* available to count as past tense. In *have you actually checked the figures?*, MFTE misses the perfect and counts *checked* as past tense on spaCy's VBD input.

In *I got the engine started*, only *got* expresses past tense. In *I've got the engine started*, neither verb does. On spaCy's input MFTE counts *started* in the second sentence because it has already tagged *got* as HGOT. An adjacent participle triggers a separate correction. In *he has got arrested again*, MFTE tags *got* as perfect and *arrested* as a GET-passive.

In *Could he get the motors started?* and *Could he get both motors started?*, *started* is a participle. MFTE changes *both* from DT to QUAN before testing for a GET-passive. On spaCy's input it therefore counts *started* as past tense in the second question. Stanza supplies VBN in both questions, so this difference in processing leaves both counts at zero.
