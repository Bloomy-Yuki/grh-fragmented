<!-- frag:readme file src/Lib/Weil/Construction/HeisenbergModel.lean -->
# `src/Lib/Weil/Construction/HeisenbergModel.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 816 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [HeisenbergModel.lean](../../../../../../src/Lib/Weil/Construction/HeisenbergModel.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Heisenberg`](02-New.Heisenberg.md) | structure | 50–64 | — | — | ⬜ | *not described yet* |
| 3 | [`Rep`](03-Rep.md) | structure | 67–82 | — | — | ⬜ | *not described yet* |
| 4 | [`IsVacuum`](04-IsVacuum.md) | class | 85–101 | — | — | ⬜ | *not described yet* |
| 5 | [`MultiplierAction`](05-MultiplierAction.md) | structure | 104–128 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `beta_ne_zero`, `beta_zero_left`, `beta_mul_beta`, `beta_zero_right`, `beta_neg_left`, `beta_neg_right`, `conj_beta`, `Rep.rho_zero_apply`](06-beta_ne_zero-and-7-more.md) | theorems | 131–193 | — | — | ⬜ | *not described yet* |
| 7 | [`IsVacuum.integral_norm_sq_eq_one`](07-IsVacuum.integral_norm_sq_eq_one.md) | lemma | 196–203 | — | — | ⬜ | *not described yet* |
| 8 | [`IsVacuum.norm_le_one`](08-IsVacuum.norm_le_one.md) | lemma | 206–222 | — | — | ⬜ | *not described yet* |
| 9 | [`moveBy`](09-moveBy.md) | def | 225–249 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `moveBy_one`, `IsVacuum.norm_beta_mul_le_one`](10-moveBy_one-and-1-more.md) | theorems | 252–289 | — | — | ⬜ | *not described yet* |
| 11 | [`IsVacuum.norm_mul_beta_mul_le`](11-IsVacuum.norm_mul_beta_mul_le.md) | lemma | 292–298 | — | — | ⬜ | *not described yet* |
| 12 | [`IsVacuum.integrable_mul_kernel`](12-IsVacuum.integrable_mul_kernel.md) | lemma | 301–307 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `IsVacuum.modelSubmodule`, `IsVacuum.Model`](13-IsVacuum.modelSubmodule-and-1-more.md) | definitions | 310–323 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `instance : CoeFun he.Model fun _ ↦ W → ℂ`, `IsVacuum.toL1`, `instance : NormedAddCommGroup he.Model`, `instance : NormedSpace ℂ he.Model`](14-instance-CoeFun-he.Model-fun-_-W-C-and-3-more.md) | definitions | 326–347 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `add_apply`, `smul_apply`, `zero_apply`, `ext`, `norm_eq_integral_norm`, `Model.integrable`, `Model.integral_mul_beta_mul_eq`](15-add_apply-and-6-more.md) | theorems | 350–387 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_apply_le`](16-norm_apply_le.md) | lemma | 390–399 | — | — | ⬜ | *not described yet* |
| 17 | [`continuous`](17-continuous.md) | lemma | 402–421 | — | — | ⬜ | *not described yet* |
| 18 | [`heisenbergRep`](18-heisenbergRep.md) | def | 424–463 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `heisenbergOp`, `vacElem`, `valueAt`](19-heisenbergOp-and-2-more.md) | definitions | 466–476 | — | — | ⬜ | *not described yet* |
| 20 | [`kernelIntegral`](20-kernelIntegral.md) | def | 479–498 | — | — | ⬜ | *not described yet* |
| 21 | [`modelInner`](21-modelInner.md) | def | 501–504 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `valueAt_apply`, `vacElem_apply`, `heisenbergOp_apply`](22-valueAt_apply-and-2-more.md) | theorems | 507–518 | — | — | ⬜ | *not described yet* |
| 23 | [`integrable_norm_sq`](23-integrable_norm_sq.md) | lemma | 521–530 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `modelInner_apply`, `conj_modelInner`](24-modelInner_apply-and-1-more.md) | theorems | 533–541 | — | — | ⬜ | *not described yet* |
| 25 | [`modelInner_heisenbergOp`](25-modelInner_heisenbergOp.md) | lemma | 544–551 | — | — | ⬜ | *not described yet* |
| 26 | [`modelInner_heisenbergOp_vacElem`](26-modelInner_heisenbergOp_vacElem.md) | lemma | 554–563 | — | — | ⬜ | *not described yet* |
| 27 | [`modelInner_self`](27-modelInner_self.md) | lemma | 566–570 | — | — | ⬜ | *not described yet* |
| 28 | [`eq_zero_of_modelInner_self`](28-eq_zero_of_modelInner_self.md) | lemma | 573–584 | — | — | ⬜ | *not described yet* |
| 29 | [`instance : CompleteSpace he.Model`](29-instance-CompleteSpace-he.Model.md) | instance | 587–619 | — | — | ⬜ | *not described yet* |
| 30 | [`Rep.integrated`](30-Rep.integrated.md) | def | 622–630 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `Rep.integrated_apply`, `Rep.map_integrated_eq_integral`](31-Rep.integrated_apply-and-1-more.md) | theorems | 633–642 | — | — | ⬜ | *not described yet* |
| 32 | [`Rep.integrated_heisenbergOp`](32-Rep.integrated_heisenbergOp.md) | lemma | 645–654 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `Rep.map_integrated`, `integrated_apply_eq_integral`, `integrated_vacElem`, `map_eq_integral`, `hom_ext`](33-Rep.map_integrated-and-4-more.md) | theorems | 657–699 | — | — | ⬜ | *not described yet* |
| 34 | [`integrated_eq_smul`](34-integrated_eq_smul.md) | lemma | 702–719 | — | — | ⬜ | *not described yet* |
| 35 | [`eq_smul_one_of_commute`](35-eq_smul_one_of_commute.md) | lemma | 722–731 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_lift`](36-exists_lift.md) | lemma | 734–750 | — | — | ⬜ | *not described yet* |
| 37 | [`integral_form_eq_mul_modelInner`](37-integral_form_eq_mul_modelInner.md) | lemma | 753–798 | — | — | ⬜ | *not described yet* |
| 38 | [`form_eq_mul_modelInner`](38-form_eq_mul_modelInner.md) | lemma | 801–816 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Analysis/HolomorphicIntegrals.lean`](../../../General/Analysis/HolomorphicIntegrals.lean/README.md)

**Used by files:** [`src/Lib/Weil/Construction/WeilData.lean`](../WeilData.lean/README.md) · [`src/Lib/Weil/Construction/WeilOperators.lean`](../WeilOperators.lean/README.md) · [`src/New/Spanning/Frames/RealPlaceGauge.lean`](../../../../New/Spanning/Frames/RealPlaceGauge.lean/README.md)
<!-- /frag:index -->
