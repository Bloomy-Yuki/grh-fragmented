<!-- frag:readme file src/Lib/PadicComparison/Descent/AlmostDescent.lean -->
# `src/Lib/PadicComparison/Descent/AlmostDescent.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 998 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [AlmostDescent.lean](../../../../../../src/Lib/PadicComparison/Descent/AlmostDescent.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `tensorCoeff`, `almostCoeff`](02-tensorCoeff-and-1-more.md) | definitions | 67–77 | — | — | ⬜ | *not described yet* |
| 3 | [`MaxIdealFlat.exists_smul_eq`](03-MaxIdealFlat.exists_smul_eq.md) | lemma | 80–93 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `instance : Algebra Ainf b`, `instance : IsScalarTower Ainf OFlat b`, `wittConstCoeff`](04-instance-Algebra-Ainf-b-and-2-more.md) | definitions | 96–117 | — | — | ⬜ | *not described yet* |
| 5 | [`isSMulRegular_tensor_witt`](05-isSMulRegular_tensor_witt.md) | lemma | 120–141 | — | — | ⬜ | *not described yet* |
| 6 | [Commands: `section VDescent`, `open RingHom hiding mk`, `open LinearMap hiding lTensor rTensor mk ker rTensor_tensor` …](06-commands.md) | commands | 144–175 | — | — | ⬜ | *not described yet* |
| 7 | [`MaxIdealTensor.isTorsionFree_of_isReduced`](07-MaxIdealTensor.isTorsionFree_of_isReduced.md) | instance | 178–200 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_faithfullyFlat_padicTest`](08-exists_faithfullyFlat_padicTest.md) | lemma | 203–282 | — | — | ⬜ | *not described yet* |
| 9 | [`instance : IsScalarTower S S M`](09-instance-IsScalarTower-S-S-M.md) | instance | 285–285 | — | — | ⬜ | *not described yet* |
| 10 | [`tensorPush`](10-tensorPush.md) | def | 288–298 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `coeffMap_comp`, `coeffMap_id`](11-coeffMap_comp-and-1-more.md) | theorems | 301–308 | — | — | ⬜ | *not described yet* |
| 12 | [`tensorCoeffMap`](12-tensorCoeffMap.md) | def | 311–315 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `tensorCoeffMap_comp`, `tensorCoeffMap_id`, `tensorPush_apply`, `tensorPush_comp`](13-tensorCoeffMap_comp-and-3-more.md) | theorems | 318–336 | — | — | ⬜ | *not described yet* |
| 14 | [`eq_of_tensorPush_eq`](14-eq_of_tensorPush_eq.md) | lemma | 339–357 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_repr_cech`](15-exists_repr_cech.md) | lemma | 360–387 | — | — | ⬜ | *not described yet* |
| 16 | [`relFreeAbOfHom`](16-relFreeAbOfHom.md) | abbrev | 390–392 | — | — | ⬜ | *not described yet* |
| 17 | [`one_tmul_eq_zero_of_tensorPush`](17-one_tmul_eq_zero_of_tensorPush.md) | lemma | 395–438 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `instance (priority`, `instance [Algebra V S] : IsScalarTower V S a.obj`, `perfectAlmostCoeff`](18-instance-priority-and-2-more.md) | definitions | 441–451 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_tensorPush_ne_zero_of_isChain`](19-exists_tensorPush_ne_zero_of_isChain.md) | lemma | 454–510 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_maximal_tensorPush_ne_zero`](20-exists_maximal_tensorPush_ne_zero.md) | lemma | 513–541 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_perfect_valuationRing_factor`](21-exists_perfect_valuationRing_factor.md) | lemma | 544–617 | — | — | ⬜ | *not described yet* |
| 22 | [`tensorPush_quotient_ne_zero`](22-tensorPush_quotient_ne_zero.md) | lemma | 620–654 | — | — | ⬜ | *not described yet* |
| 23 | [`faithfullyFlat_descent`](23-faithfullyFlat_descent.md) | lemma | 657–703 | — | — | ⬜ | *not described yet* |
| 24 | [`perfectAlgAlong`](24-perfectAlgAlong.md) | def | 706–710 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_tensorPush_ne_zero_and_dvd_total`](25-exists_tensorPush_ne_zero_and_dvd_total.md) | lemma | 713–775 | — | — | ⬜ | *not described yet* |
| 26 | [`isCover_reprMap_of_forall_subsingleton`](26-isCover_reprMap_of_forall_subsingleton.md) | lemma | 778–828 | — | — | ⬜ | *not described yet* |
| 27 | [`isCover_of_points`](27-isCover_of_points.md) | lemma | 831–877 | — | — | ⬜ | *not described yet* |
| 28 | [`Comparison.IsBijective.transfer`](28-Comparison.IsBijective.transfer.md) | lemma | 880–912 | — | — | ⬜ | *not described yet* |
| 29 | [`IsAcyclicOnPerfect`](29-IsAcyclicOnPerfect.md) | abbrev | 915–918 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_isPointwiseSurjective_and_isAcyclicAt`](30-exists_isPointwiseSurjective_and_isAcyclicAt.md) | lemma | 921–956 | — | — | ⬜ | *not described yet* |
| 31 | [`isAcyclicAt_perfectTilt`](31-isAcyclicAt_perfectTilt.md) | lemma | 959–979 | — | — | ⬜ | *not described yet* |
| 32 | [`isAcyclicOnPerfect_almostCoeff`](32-isAcyclicOnPerfect_almostCoeff.md) | lemma | 982–998 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/RelativeChains.lean`](../../../Cohomology/Etale/RelativeChains.lean/README.md) · [`src/Lib/General/Algebra/PerfectAlgebras.lean`](../../../General/Algebra/PerfectAlgebras.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Hodge/DepthVanishing.lean`](../../../Cohomology/Hodge/DepthVanishing.lean/README.md) · [`src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`](../../Primitive/PeriodCoefficients.lean/README.md) · [`src/Lib/PadicComparison/ToricTower.lean`](../../ToricTower.lean/README.md)
<!-- /frag:index -->
