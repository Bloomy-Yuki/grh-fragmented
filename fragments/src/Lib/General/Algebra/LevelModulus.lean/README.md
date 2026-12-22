<!-- frag:readme file src/Lib/General/Algebra/LevelModulus.lean -->
# `src/Lib/General/Algebra/LevelModulus.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 416 · **Fragments:** 16 · **Reviewed:** 0/16 · **Source:** [LevelModulus.lean](../../../../../../src/Lib/General/Algebra/LevelModulus.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`Rows.prod_places_le_iff`](02-Rows.prod_places_le_iff.md) | lemma | 60–64 | — | — | ⬜ | *not described yet* |
| 3 | [`LevelPlaces.levelModulus`](03-LevelPlaces.levelModulus.md) | def | 67–89 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `LevelPlaces.ideal_levelModulus_one`, `LevelPlaces.ideal_levelModulus_one_false`](04-LevelPlaces.ideal_levelModulus_one-and-1-more.md) | theorems | 92–102 | — | — | ⬜ | *not described yet* |
| 5 | [`Rows.places_levelModulus`](05-Rows.places_levelModulus.md) | lemma | 105–117 | — | — | ⬜ | *not described yet* |
| 6 | [`Rows.levelResidueAt`](06-Rows.levelResidueAt.md) | abbrev | 120–124 | — | — | ⬜ | *not described yet* |
| 7 | [`Modulus.mem_places_of_ideal_eq_prod`](07-Modulus.mem_places_of_ideal_eq_prod.md) | lemma | 127–130 | — | — | ⬜ | *not described yet* |
| 8 | [`Modulus.matrix_eq_iff_map_modulusResidue_eq`](08-Modulus.matrix_eq_iff_map_modulusResidue_eq.md) | lemma | 133–155 | — | — | ⬜ | *not described yet* |
| 9 | [`Rows.reductionGL_map_modulusResidue`](09-Rows.reductionGL_map_modulusResidue.md) | lemma | 158–179 | — | — | ⬜ | *not described yet* |
| 10 | [`Rows.liftFn_eq_residueDatum`](10-Rows.liftFn_eq_residueDatum.md) | lemma | 182–207 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_modulus_places_eq`](11-exists_modulus_places_eq.md) | lemma | 210–230 | — | — | ⬜ | *not described yet* |
| 12 | [`isSchwartzBruhat_residueDatum`](12-isSchwartzBruhat_residueDatum.md) | lemma | 233–248 | — | — | ⬜ | *not described yet* |
| 13 | [`modDatum_vacVector`](13-modDatum_vacVector.md) | lemma | 251–267 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_rho_finVec_vacElem_eq_sum_modDatum`](14-exists_rho_finVec_vacElem_eq_sum_modDatum.md) | lemma | 270–330 | — | — | ⬜ | *not described yet* |
| 15 | [`New.GaloisRep.aeval_prod_eq_zero_of_mul_pow`](15-New.GaloisRep.aeval_prod_eq_zero_of_mul_pow.md) | lemma | 333–388 | — | — | ⬜ | *not described yet* |
| 16 | [`New.GaloisRep.eval₂_prod_eq_zero_of_mul_pow`](16-New.GaloisRep.eval2_prod_eq_zero_of_mul_pow.md) | lemma | 391–416 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean`](../../../Adelic/AutomorphicForms/PAdicGauge.lean/README.md) · [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/Lib/Weil/DualPair/KernelDecay.lean`](../../../Weil/DualPair/KernelDecay.lean/README.md) · [`src/Lib/Weil/DualPair/KernelLaws.lean`](../../../Weil/DualPair/KernelLaws.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/RallisInner/SharpData.lean`](../../../SiegelWeil/RallisInner/SharpData.lean/README.md) · [`src/New/UpperBound/Objects/AuxiliaryPair.lean`](../../../../New/UpperBound/Objects/AuxiliaryPair.lean/README.md) · [`src/New/UpperBound/Objects/Columns.lean`](../../../../New/UpperBound/Objects/Columns.lean/README.md)
<!-- /frag:index -->
