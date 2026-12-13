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
