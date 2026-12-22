<!-- frag:readme file src/Lib/Shimura/GoodReduction/MultiplicativeNorm.lean -->
# `src/Lib/Shimura/GoodReduction/MultiplicativeNorm.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1048 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [MultiplicativeNorm.lean](../../../../../../src/Lib/Shimura/GoodReduction/MultiplicativeNorm.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`torsionAction`](02-torsionAction.md) | abbrev | 73–76 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `normShift_comm`, `multiplier_sq`, `isAmpleType`](03-normShift_comm-and-2-more.md) | theorems | 79–103 | — | — | ⬜ | *not described yet* |
| 4 | [`sizeAt_add`](04-sizeAt_add.md) | lemma | 106–114 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `sizeAt_eq_normShift`, `mem_torsionPoints`](05-sizeAt_eq_normShift-and-1-more.md) | theorems | 117–129 | — | — | ⬜ | *not described yet* |
| 6 | [`torsionAction_surjective`](06-torsionAction_surjective.md) | lemma | 132–143 | — | — | ⬜ | *not described yet* |
| 7 | [`normShift_comp_inverse_eq`](07-normShift_comp_inverse_eq.md) | lemma | 146–154 | — | — | ⬜ | *not described yet* |
| 8 | [`averagedPullback`](08-averagedPullback.md) | def | 157–163 | — | — | ⬜ | *not described yet* |
| 9 | [`averagedPullback_apply`](09-averagedPullback_apply.md) | lemma | 166–169 | — | — | ⬜ | *not described yet* |
| 10 | [`averagedPullback_mem_thetaSpace`](10-averagedPullback_mem_thetaSpace.md) | lemma | 172–191 | — | — | ⬜ | *not described yet* |
| 11 | [`averagedPullback_normShift_of_mem_dualLattice`](11-averagedPullback_normShift_of_mem_dualLattice.md) | lemma | 194–236 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_averagedPullback_eq_smul`](12-exists_averagedPullback_eq_smul.md) | lemma | 239–267 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_sum_normShift_eq_smul`](13-exists_sum_normShift_eq_smul.md) | lemma | 270–323 | — | — | ⬜ | *not described yet* |
| 14 | [`sum_normShift_eq_zero`](14-sum_normShift_eq_zero.md) | lemma | 326–383 | — | — | ⬜ | *not described yet* |
| 15 | [`poincareSeries_eq_conj_poincareSeries_star`](15-poincareSeries_eq_conj_poincareSeries_star.md) | lemma | 386–402 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_theta_identity`](16-exists_theta_identity.md) | lemma | 405–463 | — | — | ⬜ | *not described yet* |
| 17 | [`_root_.Valuation.map_sub_one_pow_le_of_pow_eq_one`](17-_root_.Valuation.map_sub_one_pow_le_of_pow_eq_one.md) | theorem | 466–482 | — | — | ⬜ | *not described yet* |
| 18 | [`_root_.NNReal.sq_le_of_le_max_sqrt_mul`](18-_root_.NNReal.sq_le_of_le_max_sqrt_mul.md) | theorem | 485–491 | — | — | ⬜ | *not described yet* |
| 19 | [`mul_normShift_eq_mul_normShift_sub_sum`](19-mul_normShift_eq_mul_normShift_sub_sum.md) | lemma | 494–518 | — | — | ⬜ | *not described yet* |
| 20 | [`hasShiftBound_one_of_ker`](20-hasShiftBound_one_of_ker.md) | lemma | 521–605 | — | — | ⬜ | *not described yet* |
| 21 | [`isHermitianAction_pullForm`](21-isHermitianAction_pullForm.md) | lemma | 608–617 | — | — | ⬜ | *not described yet* |
| 22 | [`hasShiftBound_of_torsionAction`](22-hasShiftBound_of_torsionAction.md) | lemma | 620–705 | — | — | ⬜ | *not described yet* |
| 23 | [`eventually_hasShiftBound`](23-eventually_hasShiftBound.md) | lemma | 708–776 | — | — | ⬜ | *not described yet* |
| 24 | [`hasMultiplicativeNorm_of_frequently_hasShiftBound`](24-hasMultiplicativeNorm_of_frequently_hasShiftBound.md) | lemma | 779–851 | — | — | ⬜ | *not described yet* |
| 25 | [`_root_.New.ThetaTori.hasMultiplicativeNorm_of_expanding`](25-_root_.New.ThetaTori.hasMultiplicativeNorm_of_expanding.md) | lemma | 854–916 | — | — | ⬜ | *not described yet* |
| 26 | [`New.ThetaTori.ThetaTorus.riemannForm_smul_add_pullForm`](26-New.ThetaTori.ThetaTorus.riemannForm_smul_add_pullForm.md) | lemma | 919–935 | — | — | ⬜ | *not described yet* |
| 27 | [`New.ThetaTori.ThetaTorus.isHermitianAction_smul_add_pullForm`](27-New.ThetaTori.ThetaTorus.isHermitianAction_smul_add_pullForm.md) | lemma | 938–956 | — | — | ⬜ | *not described yet* |
| 28 | [`New.ThetaTori.ThetaTorus.hasGoodReduction_and_val_card_eq_one`](28-New.ThetaTori.ThetaTorus.hasGoodReduction_and_val_card_eq_on.md) | lemma | 959–1048 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/NumberTheory/SUnitsAndClassNumber.lean`](../../../General/NumberTheory/SUnitsAndClassNumber.lean/README.md) · [`src/Lib/Shimura/GoodReduction/GaussSums.lean`](../GaussSums.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/PELThetaTori.lean`](../../ThetaModuli/PELThetaTori.lean/README.md)

**Used by files:** [`src/Lib/Shimura/ThetaModuli/UniversalFamily.lean`](../../ThetaModuli/UniversalFamily.lean/README.md)
<!-- /frag:index -->
