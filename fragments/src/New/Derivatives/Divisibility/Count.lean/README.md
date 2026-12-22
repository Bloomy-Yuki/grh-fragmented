<!-- frag:readme file src/New/Derivatives/Divisibility/Count.lean -->
# `src/New/Derivatives/Divisibility/Count.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 886 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [Count.lean](../../../../../../src/New/Derivatives/Divisibility/Count.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`norm_prod_factorial_le`](02-norm_prod_factorial_le.md) | lemma | 69–93 | — | — | ⬜ | *not described yet* |
| 3 | [`norm_jet_le_of_isHomogeneous`](03-norm_jet_le_of_isHomogeneous.md) | lemma | 96–114 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `minorProd`, `DirectionVar`](04-minorProd-and-1-more.md) | definitions | 117–139 | — | — | ⬜ | *not described yet* |
| 5 | [`card_directionVar_le`](05-card_directionVar_le.md) | lemma | 142–147 | — | — | ⬜ | *not described yet* |
| 6 | [`directionSubst`](06-directionSubst.md) | def | 150–157 | — | — | ⬜ | *not described yet* |
| 7 | [`linSubst_directionSubst_X`](07-linSubst_directionSubst_X.md) | lemma | 160–169 | — | — | ⬜ | *not described yet* |
| 8 | [`columnDetProd`](08-columnDetProd.md) | def | 172–179 | — | — | ⬜ | *not described yet* |
| 9 | [`map_columnDetProd`](09-map_columnDetProd.md) | lemma | 182–185 | — | — | ⬜ | *not described yet* |
| 10 | [`isHomogeneous_det_directionVar`](10-isHomogeneous_det_directionVar.md) | lemma | 188–202 | — | — | ⬜ | *not described yet* |
| 11 | [`isHomogeneous_columnDetProd`](11-isHomogeneous_columnDetProd.md) | lemma | 205–213 | — | — | ⬜ | *not described yet* |
| 12 | [`jet_columnDetProd_subst`](12-jet_columnDetProd_subst.md) | lemma | 216–258 | — | — | ⬜ | *not described yet* |
| 13 | [`dvd_subst_coupling`](13-dvd_subst_coupling.md) | lemma | 261–295 | — | — | ⬜ | *not described yet* |
| 14 | [`dvd_subst_coupling_directionSubst`](14-dvd_subst_coupling_directionSubst.md) | lemma | 298–326 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `IsChargeExponent`, `fillingCharge`](15-IsChargeExponent-and-1-more.md) | definitions | 329–342 | — | — | ⬜ | *not described yet* |
| 16 | [`fillingCharge_zero`](16-fillingCharge_zero.md) | lemma | 345–347 | — | — | ⬜ | *not described yet* |
| 17 | [`fillingCharge_congr`](17-fillingCharge_congr.md) | lemma | 350–357 | — | — | ⬜ | *not described yet* |
| 18 | [`dvd_subst_coupling_directionSubst_of_charges`](18-dvd_subst_coupling_directionSubst_of_charges.md) | lemma | 360–385 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_jet_columnDetProd_subst`](19-norm_jet_columnDetProd_subst.md) | lemma | 388–421 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `heightOneColumns`, `lowColumnCount`, `lowBoxCount`, `eraseHeightOne`](20-heightOneColumns-and-3-more.md) | definitions | 424–446 | — | — | ⬜ | *not described yet* |
| 21 | [`predictedDivisibility`](21-predictedDivisibility.md) | def | 449–466 | — | — | ⬜ | *not described yet* |
| 22 | [`deductionAt`](22-deductionAt.md) | def | 469–472 | — | — | ⬜ | *not described yet* |
| 23 | [`eraseHeightOne_empty`](23-eraseHeightOne_empty.md) | lemma | 475–478 | — | — | ⬜ | *not described yet* |
| 24 | [`deductionTerm_empty`](24-deductionTerm_empty.md) | lemma | 481–490 | — | — | ⬜ | *not described yet* |
| 25 | [`deductionTerm_eraseHeightOne`](25-deductionTerm_eraseHeightOne.md) | lemma | 493–503 | — | — | ⬜ | *not described yet* |
| 26 | [`boxes_eq_sum`](26-boxes_eq_sum.md) | lemma | 506–515 | — | — | ⬜ | *not described yet* |
| 27 | [`deductionAt_nonneg`](27-deductionAt_nonneg.md) | lemma | 518–520 | — | — | ⬜ | *not described yet* |
| 28 | [`summable_deductionAt`](28-summable_deductionAt.md) | lemma | 523–541 | — | — | ⬜ | *not described yet* |
| 29 | [`mul_tsum_deductionAt`](29-mul_tsum_deductionAt.md) | lemma | 544–583 | — | — | ⬜ | *not described yet* |
| 30 | [`mul_sum_deductionTerm_le`](30-mul_sum_deductionTerm_le.md) | lemma | 586–606 | — | — | ⬜ | *not described yet* |
| 31 | [`norm_jet_minorProd_le_of_isChargeExponent`](31-norm_jet_minorProd_le_of_isChargeExponent.md) | theorem | 609–691 | — | — | ⬜ | *not described yet* |
| 32 | [`norm_jet_minorProd_le_of_charges`](32-norm_jet_minorProd_le_of_charges.md) | theorem | 694–738 | — | — | ⬜ | *not described yet* |
| 33 | [`norm_jet_minorProd_le_of_hasNormalForm`](33-norm_jet_minorProd_le_of_hasNormalForm.md) | theorem | 741–770 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_norm_le_norm_sum_mul_eval`](34-exists_norm_le_norm_sum_mul_eval.md) | lemma | 773–816 | — | — | ⬜ | *not described yet* |
| 35 | [`minorProd_eq_sum`](35-minorProd_eq_sum.md) | lemma | 819–847 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_norm_schurJet_le_norm_jet_minorProd`](36-exists_norm_schurJet_le_norm_jet_minorProd.md) | lemma | 850–886 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Derivatives/Divisibility/NullFrames.lean`](../NullFrames.lean/README.md) · [`src/New/Derivatives/FormalGroup/ThetaProducts.lean`](../../FormalGroup/ThetaProducts.lean/README.md)

**Used by files:** [`src/New/Derivatives/Vacuum/Divisibility.lean`](../../Vacuum/Divisibility.lean/README.md) · [`src/New/UpperBound/Divisibility/JetExponent.lean`](../../../UpperBound/Divisibility/JetExponent.lean/README.md)
<!-- /frag:index -->
