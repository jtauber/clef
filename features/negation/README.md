# Negation

Synthetic negation with *no*, *neither* and *nor*, and analytic negation with *not* and its contracted forms.

MAT reports separate frequencies per 100 tokens for SYNE and XX0 [@mat]. In *Jo did not call, nor did she write*, NOT contributes one analytic negation and NOR one synthetic negation.

Pybiber also reports separate counts [@pybiber]. In *no few attempts*, Biber counts NO because FEW is on his quantifier list. Pybiber counts it because spaCy tags FEW as an adjective. MAT has already changed that tag to QUAN and misses NO.

MFTE 1.6.0.2 combines both kinds of negation under `XX0` in basic and extended mode [@mfte]. In *Jo did not call, nor did she write*, MFTE gives NOT and NOR the same tag and reports two occurrences. MAT uses `XX0` for analytic negation alone. Neither feature has a separate MFTE rule in the catalogue.
