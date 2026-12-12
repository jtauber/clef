# Negation

Synthetic negation with *no*, *neither* and *nor*, and analytic negation with *not* and its contracted forms.

MAT reports separate frequencies per 100 tokens for SYNE and XX0 [@mat]. In *Jo did not call, nor did she write*, NOT contributes one analytic negation and NOR one synthetic negation.

Pybiber also reports separate counts [@pybiber]. In *no few attempts*, Biber counts NO because FEW is on his quantifier list. Pybiber counts it because spaCy tags FEW as an adjective. MAT has already changed that tag to QUAN and misses NO.
