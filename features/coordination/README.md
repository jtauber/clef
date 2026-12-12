# Coordination

Uses of *and* to link words or phrases within a clause or to introduce a further independent clause.

MAT reports the two counts separately [@mat]. In *Mina packed ropes and blankets, and Jo checked the weather*, the first AND receives PHC (phrasal coordination) and the second receives ANDC (independent clause coordination).

Pybiber also reports two counts [@pybiber]. Both tests accept any coordinator tagged `CC`, including OR and BUT. In *a wide and shallow bowl stood on the shelf*, AND falls between two adjectives and BOWL is a subject two tokens later. Pybiber counts the same AND in both categories. The catalogue marks only phrasal coordination.

MFTE 1.6.0.2 reports `CCPhrs` and `CCCls` separately when its constituency pass is enabled [@mfte]. In *Mina packed ropes and blankets, and Jo checked the weather*, the first AND joins two plural nouns (`NNS`) and the second joins two clauses (`S`). The ordinary `CC` count covers a wider range of connectors. The earlier word-level `PHC` rule is disabled.
