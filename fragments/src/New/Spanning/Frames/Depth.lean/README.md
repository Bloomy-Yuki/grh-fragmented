<!-- frag:readme file src/New/Spanning/Frames/Depth.lean -->
# `src/New/Spanning/Frames/Depth.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 985 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [Depth.lean](../../../../../../src/New/Spanning/Frames/Depth.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`IsShortFrom.isStable`](02-IsShortFrom.isStable.md) | lemma | 51–55 | — | — | ⬜ | *not described yet* |
| 3 | [`isOpen_setOf_mem_stableProducts`](03-isOpen_setOf_mem_stableProducts.md) | lemma | 58–83 | — | — | ⬜ | *not described yet* |
| 4 | [`stableProducts_mul_left`](04-stableProducts_mul_left.md) | lemma | 86–103 | — | — | ⬜ | *not described yet* |
| 5 | [`stableProducts_unipotentBelow_mul`](05-stableProducts_unipotentBelow_mul.md) | lemma | 106–119 | — | — | ⬜ | *not described yet* |
| 6 | [`volume_stableProducts_ne_zero_ne_top`](06-volume_stableProducts_ne_zero_ne_top.md) | lemma | 122–144 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `depth_ne_zero`, `depth_ne_top`, `depth_mul_left`, `depth_unipotentBelow_mul`, `le_depth_iff`, `measurable_depth`](07-depth_ne_zero-and-5-more.md) | theorems | 147–177 | — | — | ⬜ | *not described yet* |
| 8 | [`IsCommonBound.depth_le`](08-IsCommonBound.depth_le.md) | lemma | 180–214 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `depthWeight_succ`, `depthWeight_ne_zero_and_ne_top`, `depthWeight_div_succ`, `depthWeight_mul_left`](09-depthWeight_succ-and-3-more.md) | theorems | 217–244 | — | — | ⬜ | *not described yet* |
| 10 | [`invDepthWeight_mul_left`](10-invDepthWeight_mul_left.md) | lemma | 247–255 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `measurable_depthWeight`, `PlaceData.measurable_invDepthWeight`, `isOrthogonalBelow_orthonormalPart_mulVec`](11-measurable_depthWeight-and-2-more.md) | theorems | 258–288 | — | — | ⬜ | *not described yet* |
| 12 | [`floorMassLe_depth_pow`](12-floorMassLe_depth_pow.md) | lemma | 291–321 | — | — | ⬜ | *not described yet* |
| 13 | [`floorsConst`](13-floorsConst.md) | abbrev | 324–326 | — | — | ⬜ | *not described yet* |
| 14 | [`mulVec_apply_inl_of_mem_floorGroup`](14-mulVec_apply_inl_of_mem_floorGroup.md) | lemma | 329–338 | — | — | ⬜ | *not described yet* |
| 15 | [`lintegral_depth_pow_section_le`](15-lintegral_depth_pow_section_le.md) | lemma | 341–408 | — | — | ⬜ | *not described yet* |
| 16 | [`lintegral_invDepthWeight_succ_le`](16-lintegral_invDepthWeight_succ_le.md) | lemma | 411–439 | — | — | ⬜ | *not described yet* |
| 17 | [`lintegral_invDepthWeight_le`](17-lintegral_invDepthWeight_le.md) | lemma | 442–494 | — | — | ⬜ | *not described yet* |
| 18 | [`lintegral_mul_invDepthWeight_le`](18-lintegral_mul_invDepthWeight_le.md) | lemma | 497–520 | — | — | ⬜ | *not described yet* |
| 19 | [`floorConst`](19-floorConst.md) | abbrev | 523–526 | — | — | ⬜ | *not described yet* |
| 20 | [`form_sub_form_heisenbergElem_inv_mulVec`](20-form_sub_form_heisenbergElem_inv_mulVec.md) | lemma | 529–552 | — | — | ⬜ | *not described yet* |
| 21 | [`closeBelow`](21-closeBelow.md) | def | 555–558 | — | — | ⬜ | *not described yet* |
| 22 | [`hasMatrixSize_mul_inv_sub_one`](22-hasMatrixSize_mul_inv_sub_one.md) | lemma | 561–584 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_lift_of_mem_closeBelow`](23-exists_lift_of_mem_closeBelow.md) | lemma | 587–615 | — | — | ⬜ | *not described yet* |
| 24 | [`form_inv_mulVec_inv_mulVec_cancel`](24-form_inv_mulVec_inv_mulVec_cancel.md) | lemma | 618–626 | — | — | ⬜ | *not described yet* |
| 25 | [`star_smul_orthonormalPart_dotProduct`](25-star_smul_orthonormalPart_dotProduct.md) | lemma | 629–637 | — | — | ⬜ | *not described yet* |
| 26 | [`lintegral_heisenbergMeasure_inv_depth_le`](26-lintegral_heisenbergMeasure_inv_depth_le.md) | lemma | 640–684 | — | — | ⬜ | *not described yet* |
| 27 | [`lintegral_depthWeight_succ_le`](27-lintegral_depthWeight_succ_le.md) | lemma | 687–743 | — | — | ⬜ | *not described yet* |
| 28 | [`lintegral_depthWeight_le`](28-lintegral_depthWeight_le.md) | lemma | 746–796 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_hasMatrixSize_of_isNear`](29-exists_hasMatrixSize_of_isNear.md) | lemma | 799–833 | — | — | ⬜ | *not described yet* |
| 30 | [`hasShortDual_of_mem_stableProducts`](30-hasShortDual_of_mem_stableProducts.md) | lemma | 836–852 | — | — | ⬜ | *not described yet* |
| 31 | [`gaugesDifferLe_last_quotient_of_close`](31-gaugesDifferLe_last_quotient_of_close.md) | lemma | 855–876 | — | — | ⬜ | *not described yet* |
| 32 | [`hasMatrixSize_sub_one_of_forall_stableProducts`](32-hasMatrixSize_sub_one_of_forall_stableProducts.md) | lemma | 879–905 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_unit_mem_stableProducts_of_isHead`](33-exists_unit_mem_stableProducts_of_isHead.md) | lemma | 908–947 | — | — | ⬜ | *not described yet* |
| 34 | [`hasMatrixSize_sub_one_of_stableProducts`](34-hasMatrixSize_sub_one_of_stableProducts.md) | lemma | 950–985 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Frames/QuadricPlancherel.lean`](../QuadricPlancherel.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/Densities.lean`](../Densities.lean/README.md)
<!-- /frag:index -->
