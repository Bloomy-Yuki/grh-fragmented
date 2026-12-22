<!-- frag:readme file src/New/Congruences/FirstOrder/TrianglePrimes.lean -->
# `src/New/Congruences/FirstOrder/TrianglePrimes.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 742 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [TrianglePrimes.lean](../../../../../../src/New/Congruences/FirstOrder/TrianglePrimes.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–72 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Selmer.mul_prod_pow_sub_pow_dvd`](02-New.Selmer.mul_prod_pow_sub_pow_dvd.md) | lemma | 75–99 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Selmer.linearIndependent_of_notMem_span_Iio`](03-New.Selmer.linearIndependent_of_notMem_span_Iio.md) | lemma | 102–112 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Selmer.surjective_of_linearIndependent_cast`](04-New.Selmer.surjective_of_linearIndependent_cast.md) | lemma | 115–151 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Selmer.exists_isKummerMap_notMem_span`](05-New.Selmer.exists_isKummerMap_notMem_span.md) | lemma | 154–179 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Selmer.exists_apply_eq_prod_mul`](06-New.Selmer.exists_apply_eq_prod_mul.md) | lemma | 182–209 | — | — | ⬜ | *not described yet* |
| 7 | [`New.Selmer.exists_separating_element`](07-New.Selmer.exists_separating_element.md) | lemma | 212–253 | — | — | ⬜ | *not described yet* |
| 8 | [`New.Selmer.additive_apply_pow_mul_conj`](08-New.Selmer.additive_apply_pow_mul_conj.md) | lemma | 256–283 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Selmer.HasKummerType.eventually_eq_two_mul`](09-New.Selmer.HasKummerType.eventually_eq_two_mul.md) | lemma | 286–302 | — | — | ⬜ | *not described yet* |
| 10 | [`New.Selmer.evenClasses_eventually_eq_two_nsmul`](10-New.Selmer.evenClasses_eventually_eq_two_nsmul.md) | lemma | 305–341 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Selmer.exists_forall_of_wellFoundedLT`](11-New.Selmer.exists_forall_of_wellFoundedLT.md) | lemma | 344–358 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Selmer.TriangleEntry`](12-New.Selmer.TriangleEntry.md) | structure | 361–373 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Selmer.TriangleEntry.MayFollow`](13-New.Selmer.TriangleEntry.MayFollow.md) | structure | 376–414 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Selmer.eventually_primeBelowPlus_notMem`](14-New.Selmer.eventually_primeBelowPlus_notMem.md) | lemma | 417–425 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Selmer.TriangleEntry.exists_mayFollow`](15-New.Selmer.TriangleEntry.exists_mayFollow.md) | lemma | 428–497 | — | — | ⬜ | *not described yet* |
| 16 | [`New.Selmer.TriangleEntry.nonempty`](16-New.Selmer.TriangleEntry.nonempty.md) | instance | 500–508 | — | — | ⬜ | *not described yet* |
| 17 | [`New.Selmer.TriangleEntry.exists_forall_mayFollow`](17-New.Selmer.TriangleEntry.exists_forall_mayFollow.md) | lemma | 511–549 | — | — | ⬜ | *not described yet* |
| 18 | [`New.Selmer.TriangleEntry.primeBelowPlus_injective_of_mayFollow`](18-New.Selmer.TriangleEntry.primeBelowPlus_injective_of_mayFoll.md) | lemma | 552–560 | — | — | ⬜ | *not described yet* |
| 19 | [`New.Selmer.TriangleEntry.isTameGeneratorFamily`](19-New.Selmer.TriangleEntry.isTameGeneratorFamily.md) | lemma | 563–571 | — | — | ⬜ | *not described yet* |
| 20 | [`New.Selmer.TriangleEntry.nsmul_tameGenerator_eq_zero_of_mayFollow`](20-New.Selmer.TriangleEntry.nsmul_tameGenerator_eq_zero_of_mayF.md) | lemma | 574–633 | — | — | ⬜ | *not described yet* |
| 21 | [`New.Selmer.IsNuSplitPlace.prime_pow_dvd_q_sub_one`](21-New.Selmer.IsNuSplitPlace.prime_pow_dvd_q_sub_one.md) | lemma | 636–644 | — | — | ⬜ | *not described yet* |
| 22 | [`New.Selmer.isConjApart_of_injective_primeBelowPlus`](22-New.Selmer.isConjApart_of_injective_primeBelowPlus.md) | lemma | 647–656 | — | — | ⬜ | *not described yet* |
| 23 | [`New.Selmer.exists_isPrimeTriangle`](23-New.Selmer.exists_isPrimeTriangle.md) | lemma | 659–742 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cyclotomic/OddSha.lean`](../../../../Lib/Cyclotomic/OddSha.lean/README.md) · [`src/Lib/GaloisRep/TaylorWiles.lean`](../../../../Lib/GaloisRep/TaylorWiles.lean/README.md) · [`src/New/Congruences/FirstOrder/KummerMaps.lean`](../KummerMaps.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/DenominatorBound.lean`](../DenominatorBound.lean/README.md)
<!-- /frag:index -->
