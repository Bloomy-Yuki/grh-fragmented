<!-- frag:readme file src/New/UpperBound/Size/ShortColumns.lean -->
# `src/New/UpperBound/Size/ShortColumns.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1101 · **Fragments:** 50 · **Reviewed:** 0/50 · **Source:** [ShortColumns.lean](../../../../../../src/New/UpperBound/Size/ShortColumns.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `localPrimeSum`, `localPrimeSumTotal`, `gain`, `IsSmallNonsplit`, `IsPlusMinusOneModLifts`, `loss`, `ceilLogLifts`, `transferExponent`, `collisionExponent`, `o₀`](02-localPrimeSum-and-9-more.md) | definitions | 69–125 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `IsExceptional`, `IsCollision`](03-IsExceptional-and-1-more.md) | definitions | 128–139 | — | — | ⬜ | *not described yet* |
| 4 | [`collisionSum`](04-collisionSum.md) | def | 142–148 | — | — | ⬜ | *not described yet* |
| 5 | [`IsShort`](05-IsShort.md) | def | 151–173 | — | — | ⬜ | *not described yet* |
| 6 | [`IsShort.sub_translate`](06-IsShort.sub_translate.md) | lemma | 176–202 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_weylEval_le_one_of_integral`](07-norm_weylEval_le_one_of_integral.md) | lemma | 205–216 | — | — | ⬜ | *not described yet* |
| 8 | [`weylRep_mul_weylRep_zero`](08-weylRep_mul_weylRep_zero.md) | lemma | 219–227 | — | — | ⬜ | *not described yet* |
| 9 | [`norm_weylRep_mulVec_det_smul_weylEval_le_one`](09-norm_weylRep_mulVec_det_smul_weylEval_le_one.md) | lemma | 230–292 | — | — | ⬜ | *not described yet* |
| 10 | [`weylNormSq_det_smul_weylRep_mulVec_weylEval_le`](10-weylNormSq_det_smul_weylRep_mulVec_weylEval_le.md) | lemma | 295–353 | — | — | ⬜ | *not described yet* |
| 11 | [`isShort_deltaForm`](11-isShort_deltaForm.md) | lemma | 356–384 | — | — | ⬜ | *not described yet* |
| 12 | [`span_isShort_eq_top`](12-span_isShort_eq_top.md) | lemma | 387–458 | — | — | ⬜ | *not described yet* |
| 13 | [`algFormCentralRep`](13-algFormCentralRep.md) | def | 461–467 | — | — | ⬜ | *not described yet* |
| 14 | [`coe_algFormCentralRep_apply`](14-coe_algFormCentralRep_apply.md) | lemma | 470–476 | — | — | ⬜ | *not described yet* |
| 15 | [`sum_pow_apply_eq_zero_iff_exists_eq_sub`](15-sum_pow_apply_eq_zero_iff_exists_eq_sub.md) | lemma | 479–500 | — | — | ⬜ | *not described yet* |
| 16 | [`iInf_ker_sum_pow_eq_range`](16-iInf_ker_sum_pow_eq_range.md) | lemma | 503–547 | — | — | ⬜ | *not described yet* |
| 17 | [`relIndex_mul_finrank_levelSpace`](17-relIndex_mul_finrank_levelSpace.md) | lemma | 550–562 | — | — | ⬜ | *not described yet* |
| 18 | [`span_setOf_mem_eq_top_of_eq_range`](18-span_setOf_mem_eq_top_of_eq_range.md) | lemma | 565–576 | — | — | ⬜ | *not described yet* |
| 19 | [`not_isChosen_of_N_mem`](19-not_isChosen_of_N_mem.md) | lemma | 579–598 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_levelX`](20-mem_levelX.md) | lemma | 601–627 | — | — | ⬜ | *not described yet* |
| 21 | [`inf_supportedOn_le_chosenLevel`](21-inf_supportedOn_le_chosenLevel.md) | lemma | 630–637 | — | — | ⬜ | *not described yet* |
| 22 | [`IsScalingAt`](22-IsScalingAt.md) | def | 640–643 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_isScalingAt_valuation_pow_iff`](23-exists_isScalingAt_valuation_pow_iff.md) | lemma | 646–675 | — | — | ⬜ | *not described yet* |
| 24 | [`scalingGenerator`](24-scalingGenerator.md) | def | 678–682 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `isScalingAt_scalingGenerator`, `valuation_scalingGenerator_pow_sub_one_lt_one_iff`](25-isScalingAt_scalingGenerator-and-1-more.md) | theorems | 685–695 | — | — | ⬜ | *not described yet* |
| 26 | [`scalarFin_mem_maxCompactAt_of_isScalingAt`](26-scalarFin_mem_maxCompactAt_of_isScalingAt.md) | lemma | 698–707 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `scalarFin_scalingGenerator_mem_maxCompactAt`, `scalarFin_scalingGenerator_mem_chosenLevel`](27-scalarFin_scalingGenerator_mem_maxCompactAt-and-1-more.md) | theorems | 710–724 | — | — | ⬜ | *not described yet* |
| 28 | [`scalarFin_scalingGenerator_pow_mem_levelX_iff`](28-scalarFin_scalingGenerator_pow_mem_levelX_iff.md) | lemma | 727–754 | — | — | ⬜ | *not described yet* |
| 29 | [`centralRep`](29-centralRep.md) | def | 757–762 | — | — | ⬜ | *not described yet* |
| 30 | [`coe_centralRep_apply`](30-coe_centralRep_apply.md) | lemma | 765–768 | — | — | ⬜ | *not described yet* |
| 31 | [`algFormCentralRep_scalingGenerator_pow`](31-algFormCentralRep_scalingGenerator_pow.md) | lemma | 771–789 | — | — | ⬜ | *not described yet* |
| 32 | [`centralRep_scalingGenerator_pow_eq_one`](32-centralRep_scalingGenerator_pow_eq_one.md) | lemma | 792–794 | — | — | ⬜ | *not described yet* |
| 33 | [`ramifiedSourceForms`](33-ramifiedSourceForms.md) | def | 797–800 | — | — | ⬜ | *not described yet* |
| 34 | [`cast_N_sub_one_ne_zero`](34-cast_N_sub_one_ne_zero.md) | lemma | 803–804 | — | — | ⬜ | *not described yet* |
| 35 | [`ramifyingOp`](35-ramifyingOp.md) | def | 807–811 | — | — | ⬜ | *not described yet* |
| 36 | [`ramifiedSourceForms_eq_range`](36-ramifiedSourceForms_eq_range.md) | lemma | 814–822 | — | — | ⬜ | *not described yet* |
| 37 | [`sum_scalingGenerator_pow_eq_zero_iff_exists_eq_sub`](37-sum_scalingGenerator_pow_eq_zero_iff_exists_eq_sub.md) | theorem | 825–850 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_eq_sub_scalingGenerator`](38-exists_eq_sub_scalingGenerator.md) | lemma | 853–868 | — | — | ⬜ | *not described yet* |
| 39 | [`sum_height_mul_columnCount_le`](39-sum_height_mul_columnCount_le.md) | lemma | 871–881 | — | — | ⬜ | *not described yet* |
| 40 | [`N_sub_one_le_relIndex_levelX`](40-N_sub_one_le_relIndex_levelX.md) | lemma | 884–894 | — | — | ⬜ | *not described yet* |
| 41 | [`coe_mem_levelSpace_sup_zpowers`](41-coe_mem_levelSpace_sup_zpowers.md) | lemma | 897–918 | — | — | ⬜ | *not described yet* |
| 42 | [`finrank_ker_one_sub_scalingGenerator_le`](42-finrank_ker_one_sub_scalingGenerator_le.md) | lemma | 921–966 | — | — | ⬜ | *not described yet* |
| 43 | [`_root_.New.finrank_ker_mul_le`](43-_root_.New.finrank_ker_mul_le.md) | lemma | 969–977 | — | — | ⬜ | *not described yet* |
| 44 | [Short theorems: `ramifyingOp_empty`, `ramifyingOp_cons`](44-ramifyingOp_empty-and-1-more.md) | theorems | 980–989 | — | — | ⬜ | *not described yet* |
| 45 | [`finrank_ker_ramifyingOp_le`](45-finrank_ker_ramifyingOp_le.md) | lemma | 992–1015 | — | — | ⬜ | *not described yet* |
| 46 | [`le_finrank_ramifiedSourceForms`](46-le_finrank_ramifiedSourceForms.md) | lemma | 1018–1029 | — | — | ⬜ | *not described yet* |
| 47 | [`f_div_N_sub_one_le`](47-f_div_N_sub_one_le.md) | lemma | 1032–1038 | — | — | ⬜ | *not described yet* |
| 48 | [`isShort_ramifyingOp`](48-isShort_ramifyingOp.md) | lemma | 1041–1054 | — | — | ⬜ | *not described yet* |
| 49 | [`span_isShort_eq_top`](49-span_isShort_eq_top.md) | lemma | 1057–1079 | — | — | ⬜ | *not described yet* |
| 50 | [`span_isShort_ramifiedSourceForms_eq_top`](50-span_isShort_ramifiedSourceForms_eq_top.md) | lemma | 1082–1101 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/FormalGroup/PrimeNotation.lean`](../../../../Lib/CM/FormalGroup/PrimeNotation.lean/README.md) · [`src/Lib/GLn/Dual.lean`](../../../../Lib/GLn/Dual.lean/README.md) · [`src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean`](../../Kernels/JetConjugatesAndBounds.lean/README.md) · [`src/New/UpperBound/Objects/Columns.lean`](../../Objects/Columns.lean/README.md)

**Used by files:** [`src/New/Derivatives/Sharpness/NearPairs.lean`](../../../Derivatives/Sharpness/NearPairs.lean/README.md) · [`src/New/OneLift/HeckeValues/CentralAction.lean`](../../../OneLift/HeckeValues/CentralAction.lean/README.md) · [`src/New/Spanning/Unfolding/FillingAdmissible.lean`](../../../Spanning/Unfolding/FillingAdmissible.lean/README.md) · [`src/New/UpperBound/Seesaw/GoodDatum.lean`](../../Seesaw/GoodDatum.lean/README.md) · [`src/New/UpperBound/Size/ClassCount.lean`](../ClassCount.lean/README.md)
<!-- /frag:index -->
