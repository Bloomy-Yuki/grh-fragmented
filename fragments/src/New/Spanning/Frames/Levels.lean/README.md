<!-- frag:readme file src/New/Spanning/Frames/Levels.lean -->
# `src/New/Spanning/Frames/Levels.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 919 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [Levels.lean](../../../../../../src/New/Spanning/Frames/Levels.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`PlaceData`](02-PlaceData.md) | structure | 60–110 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `ae_topFloorMeasure_mem_floorGroup`, `map_orbitPoint_topFloorMeasure`, `ae_measureH_mem_besselH`, `measureH_mconv_dirac`, `measureH_setOf_mul_mem_boxSet_le_one`](03-ae_topFloorMeasure_mem_floorGroup-and-4-more.md) | theorems | 113–153 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `floorMeasure`, `instance : SFinite (F.floorMeasure l)`, `partialGroupMeasure`, `groupMeasure`, `quotientMeasureFrom`, `IsNear`, `blockRank`, `FreeIndex`, `freeIndex`, `orthonormalPart`](04-floorMeasure-and-9-more.md) | definitions | 156–214 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `IsShortFrom`, `IsStable`, `stableProducts`, `depth`, `volumeExponent`, `depthWeight`, `commonVectors`, `productDifferences`](05-IsShortFrom-and-7-more.md) | definitions | 217–267 | — | — | ⬜ | *not described yet* |
| 6 | [`IsCommonBound`](06-IsCommonBound.md) | structure | 270–285 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `floorModulus`, `floorIndexEnum`, `upperGram`](07-floorModulus-and-2-more.md) | definitions | 288–306 | — | — | ⬜ | *not described yet* |
| 8 | [`floorIndexEnum_injective`](08-floorIndexEnum_injective.md) | lemma | 309–314 | — | — | ⬜ | *not described yet* |
| 9 | [`mem_range_floorIndexEnum`](09-mem_range_floorIndexEnum.md) | lemma | 317–331 | — | — | ⬜ | *not described yet* |
| 10 | [`gram_inclMatrix_floorIndexEnum`](10-gram_inclMatrix_floorIndexEnum.md) | lemma | 334–345 | — | — | ⬜ | *not described yet* |
| 11 | [`floorQuadricMeasure_castSucc_eq_map`](11-floorQuadricMeasure_castSucc_eq_map.md) | lemma | 348–378 | — | — | ⬜ | *not described yet* |
| 12 | [`inclMatrix_mulVec_flatChart_eq_heisenbergElem_mulVec`](12-inclMatrix_mulVec_flatChart_eq_heisenbergElem_mulVec.md) | lemma | 381–422 | — | — | ⬜ | *not described yet* |
| 13 | [`measurePreserving_orbitPoint`](13-measurePreserving_orbitPoint.md) | lemma | 425–481 | — | — | ⬜ | *not described yet* |
| 14 | [`measurePreserving_mulVec_orbitPoint`](14-measurePreserving_mulVec_orbitPoint.md) | lemma | 484–512 | — | — | ⬜ | *not described yet* |
| 15 | [`ae_floorMeasure_mem`](15-ae_floorMeasure_mem.md) | lemma | 515–530 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `lintegral_floorMeasure_congr`, `floorMeasure_top`](16-lintegral_floorMeasure_congr-and-1-more.md) | theorems | 533–545 | — | — | ⬜ | *not described yet* |
| 17 | [`quotientMeasureFrom_eq_succ_mconv`](17-quotientMeasureFrom_eq_succ_mconv.md) | lemma | 548–559 | — | — | ⬜ | *not described yet* |
| 18 | [`descConv_floorMeasure_succ`](18-descConv_floorMeasure_succ.md) | lemma | 562–578 | — | — | ⬜ | *not described yet* |
| 19 | [`weylRatio_succ_mul_floorWeyl_inv`](19-weylRatio_succ_mul_floorWeyl_inv.md) | lemma | 581–592 | — | — | ⬜ | *not described yet* |
| 20 | [`lintegral_weylRatio_mul`](20-lintegral_weylRatio_mul.md) | lemma | 595–642 | — | — | ⬜ | *not described yet* |
| 21 | [`lintegral_floorMeasure_mul_right`](21-lintegral_floorMeasure_mul_right.md) | lemma | 645–691 | — | — | ⬜ | *not described yet* |
| 22 | [`ae_partialGroupMeasure_mem`](22-ae_partialGroupMeasure_mem.md) | lemma | 694–701 | — | — | ⬜ | *not described yet* |
| 23 | [`partialGroupMeasure_mconv_dirac`](23-partialGroupMeasure_mconv_dirac.md) | lemma | 704–752 | — | — | ⬜ | *not described yet* |
| 24 | [`isMulRightInvariant_groupMeasure`](24-isMulRightInvariant_groupMeasure.md) | instance | 755–760 | — | — | ⬜ | *not described yet* |
| 25 | [`partialGroupMeasure_zero_eq`](25-partialGroupMeasure_zero_eq.md) | lemma | 763–785 | — | — | ⬜ | *not described yet* |
| 26 | [`floorMeasure_ne_zero`](26-floorMeasure_ne_zero.md) | lemma | 788–804 | — | — | ⬜ | *not described yet* |
| 27 | [`partialGroupMeasure_ne_zero`](27-partialGroupMeasure_ne_zero.md) | lemma | 807–835 | — | — | ⬜ | *not described yet* |
| 28 | [`lintegral_mul_left_eq_of_factor`](28-lintegral_mul_left_eq_of_factor.md) | lemma | 838–881 | — | — | ⬜ | *not described yet* |
| 29 | [`lintegral_partialGroupMeasure_weylElem_inv_mul`](29-lintegral_partialGroupMeasure_weylElem_inv_mul.md) | lemma | 884–919 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean`](../../../../Lib/DiscreteSeries/Bruhat/FloorMeasures.lean/README.md) · [`src/New/Spanning/Frames/Lengths.lean`](../Lengths.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/Correlations.lean`](../Correlations.lean/README.md)
<!-- /frag:index -->
