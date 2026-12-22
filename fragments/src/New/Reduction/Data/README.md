<!-- frag:readme dir src/New/Reduction/Data -->
# `src/New/Reduction/Data/`

<!-- frag:description -->
The objects on which the argument runs, and their sizes. A good reading order is:

1. `FieldsAndPlaces`: the parameters $q_0,d$, the field $E$, and its infinite places as residue classes in $(\mathbb{Z}/q_1)^\times$.
2. `AdmissibleData`: the structure `New.Data P` with the scales $x\ll x_1\ll b$, the ranks, the weights and the primes $p_0,p_1,N$.
3. `LevelAndTwists`: weights of the lifts, the size of the level $N$, and twists.
4. `Magnitudes` and `Sizes`: the automatic comparison of sizes, and a table of concrete bounds.
5. `Existence`: such data exist at every large $x$. It can be read last, since the other files only use its final theorem.
<!-- /frag:description -->

<!-- frag:index -->
| Entry | Type | Fragments | Reviewed | Avg health | Needs attention |
|---|---|---|---|---|---|
| [AdmissibleData.lean](AdmissibleData.lean/README.md) | file | 11 | 0/11 | 8.6/10 |  |
| [Existence.lean](Existence.lean/README.md) | file | 34 | 0/34 | 9.0/10 |  |
| [FieldsAndPlaces.lean](FieldsAndPlaces.lean/README.md) | file | 34 | 0/34 | 9.1/10 |  |
| [LevelAndTwists.lean](LevelAndTwists.lean/README.md) | file | 24 | 0/24 | 8.8/10 |  |
| [Magnitudes.lean](Magnitudes.lean/README.md) | file | 34 | 0/34 | 8.7/10 |  |
| [Sizes.lean](Sizes.lean/README.md) | file | 14 | 0/14 | 8.5/10 |  |
<!-- /frag:index -->
