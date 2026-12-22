<!-- frag:readme file src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean -->
# `src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1131 · **Fragments:** 55 · **Reviewed:** 0/55 · **Source:** [FloorGroups.lean](../../../../../../src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `floorOf`, `oppositeIndex`](02-floorOf-and-1-more.md) | definitions | 67–83 | — | — | ⬜ | *not described yet* |
| 3 | [`orbitPoint`](03-orbitPoint.md) | def | 86–93 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `floorOf_level_cases`, `oppositeIndex_oppositeIndex`, `floorOf_oppositeIndex`](04-floorOf_level_cases-and-2-more.md) | theorems | 96–110 | — | — | ⬜ | *not described yet* |
| 5 | [`level_oppositeIndex_add_level`](05-level_oppositeIndex_add_level.md) | lemma | 113–121 | — | — | ⬜ | *not described yet* |
| 6 | [`oppositeIndex_involutive_and_floorOf_level`](06-oppositeIndex_involutive_and_floorOf_level.md) | lemma | 124–130 | — | — | ⬜ | *not described yet* |
| 7 | [`splitGram_eq_ite_oppositeIndex`](07-splitGram_eq_ite_oppositeIndex.md) | lemma | 133–141 | — | — | ⬜ | *not described yet* |
| 8 | [`weylOn`](08-weylOn.md) | def | 144–171 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `weylElem`, `floorWeyl`](09-weylElem-and-1-more.md) | definitions | 174–181 | — | — | ⬜ | *not described yet* |
| 10 | [`inverse_star_unit`](10-inverse_star_unit.md) | lemma | 184–187 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `_root_.New.Shape.Form.floorGroup`, `_root_.New.Shape.Form.unipotentBelow`, `floorUnipotent`](11-_root_.New.Shape.Form.floorGroup-and-2-more.md) | definitions | 190–206 | — | — | ⬜ | *not described yet* |
| 12 | [`_root_.New.Shape.Form.partialUnitriangularGroup`](12-_root_.New.Shape.Form.partialUnitriangularGroup.md) | def | 209–222 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_floorGroup`](13-mem_floorGroup.md) | lemma | 225–237 | — | — | ⬜ | *not described yet* |
| 14 | [`floorGroup_apply_row`](14-floorGroup_apply_row.md) | lemma | 240–250 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `apply_eq_one_apply_of_mem_floorGroup`, `mem_unipotentBelow`, `mem_partialUnitriangularGroup`, `floorOf_besselFrame`](15-apply_eq_one_apply_of_mem_floorGroup-and-3-more.md) | theorems | 253–284 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `orbitPoint_eq_iff`, `eq_besselFrame_of_floorOf_eq`](16-orbitPoint_eq_iff-and-1-more.md) | theorems | 287–303 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_partialUnitriangularGroup_succ_iff`](17-mem_partialUnitriangularGroup_succ_iff.md) | lemma | 306–329 | — | — | ⬜ | *not described yet* |
| 18 | [`inv_mul_mem_of_orbitPoint_eq`](18-inv_mul_mem_of_orbitPoint_eq.md) | lemma | 332–347 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `_root_.New.mem_partialUnitriangularGroup_of_mem_besselU`, `unipotentBelow_eq_besselU`, `unipotentBelow_le_besselU`, `unipotentBelow_le_partialUnitriangularGroup`, `unipotentBelow_le_succ`, `partialUnitriangularGroup_anti`, `floorGroup_anti`, `floorGroup_zero`, `floorGroup_eq_bot`, `partialUnitriangularGroup_add_two_eq_besselU`](19-_root_.New.mem_partialUnitriangularGroup_of_mem_be-and-9-more.md) | theorems | 350–406 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `partialUnitriangularGroup_inf_floorGroup_last`, `_root_.New.mem_partialUnitriangularGroup_of_mem_floorGroup`](20-partialUnitriangularGroup_inf_floorGroup_last-and-1-more.md) | theorems | 409–421 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_one_of_mem_floorGroup_inf`](21-eq_one_of_mem_floorGroup_inf.md) | lemma | 424–433 | — | — | ⬜ | *not described yet* |
| 22 | [`floorUnipotent_superdiag_eq_zero`](22-floorUnipotent_superdiag_eq_zero.md) | lemma | 436–448 | — | — | ⬜ | *not described yet* |
| 23 | [`conj_mem_unipotentBelow`](23-conj_mem_unipotentBelow.md) | lemma | 451–461 | — | — | ⬜ | *not described yet* |
| 24 | [`conj_mem_floorUnipotent`](24-conj_mem_floorUnipotent.md) | lemma | 464–470 | — | — | ⬜ | *not described yet* |
| 25 | [`superdiag_conj_eq`](25-superdiag_conj_eq.md) | lemma | 473–491 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `splitGram_col`, `splitGram_mulVec_apply`, `vecMul_splitGram_apply`, `splitGram_mulVec_and_vecMul_apply`, `inclMatrix_val_mulVec`](26-splitGram_col-and-4-more.md) | theorems | 494–538 | — | — | ⬜ | *not described yet* |
| 27 | [`inclMatrix_mulVec_floor_block`](27-inclMatrix_mulVec_floor_block.md) | lemma | 541–559 | — | — | ⬜ | *not described yet* |
| 28 | [`floorGroup_apply_besselFrame`](28-floorGroup_apply_besselFrame.md) | lemma | 562–581 | — | — | ⬜ | *not described yet* |
| 29 | [`weylOn_apply_of_swapped`](29-weylOn_apply_of_swapped.md) | lemma | 584–591 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `weylOn_apply_of_not_swapped`, `floorWeyl_mem_floorGroup`](30-weylOn_apply_of_not_swapped-and-1-more.md) | theorems | 594–605 | — | — | ⬜ | *not described yet* |
| 31 | [`commute_weylOn`](31-commute_weylOn.md) | lemma | 608–636 | — | — | ⬜ | *not described yet* |
| 32 | [`weylElem_zero`](32-weylElem_zero.md) | lemma | 639–642 | — | — | ⬜ | *not described yet* |
| 33 | [`weylElem_succ`](33-weylElem_succ.md) | lemma | 645–660 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `weylElem_update`, `commute_weylElem`, `weylElem_star`, `weylElem_left_comm`, `weylElem_inv_left_comm`, `weylElem_mul_left_comm`, `frameGram_eq_form_orbitPoint`, `frameGram_floorWeyl`](34-weylElem_update-and-7-more.md) | theorems | 663–718 | — | — | ⬜ | *not described yet* |
| 35 | [`leadingMinor_submatrix_mul_of_mem_partialUnitriangularGroup`](35-leadingMinor_submatrix_mul_of_mem_partialUnitriangularGroup.md) | lemma | 721–755 | — | — | ⬜ | *not described yet* |
| 36 | [`leadingMinor_frameGram_partialUnitriangularGroup_mul`](36-leadingMinor_frameGram_partialUnitriangularGroup_mul.md) | lemma | 758–779 | — | — | ⬜ | *not described yet* |
| 37 | [`_root_.New.Filling.leadingMinor_frameGram_besselU_mul`](37-_root_.New.Filling.leadingMinor_frameGram_besselU_mul.md) | lemma | 782–790 | — | — | ⬜ | *not described yet* |
| 38 | [`leadingMinor_frameGram_weylElem`](38-leadingMinor_frameGram_weylElem.md) | lemma | 793–811 | — | — | ⬜ | *not described yet* |
| 39 | [`level_le_or_exists_eq_eStar`](39-level_le_or_exists_eq_eStar.md) | lemma | 814–819 | — | — | ⬜ | *not described yet* |
| 40 | [`unipotentBelow_mulVec_apply`](40-unipotentBelow_mulVec_apply.md) | lemma | 822–833 | — | — | ⬜ | *not described yet* |
| 41 | [`partialUnitriangularGroup_apply_eStar`](41-partialUnitriangularGroup_apply_eStar.md) | lemma | 836–865 | — | — | ⬜ | *not described yet* |
| 42 | [`partialUnitriangularGroup_mulVec_eStar`](42-partialUnitriangularGroup_mulVec_eStar.md) | lemma | 868–879 | — | — | ⬜ | *not described yet* |
| 43 | [Short definitions: `Shape.Form.besselH`, `Shape.Form.besselS`](43-Shape.Form.besselH-and-1-more.md) | definitions | 882–901 | — | — | ⬜ | *not described yet* |
| 44 | [`instance [h : IsHermitianUnit T] : IsHermitianUnit T.splitG…`](44-instance-h-IsHermitianUnit-T-IsHermitianUnit-T.splitG.md) | instance | 904–915 | — | — | ⬜ | *not described yet* |
| 45 | [`frameImage_mul_of_mem_agreeWithOneOn`](45-frameImage_mul_of_mem_agreeWithOneOn.md) | lemma | 918–932 | — | — | ⬜ | *not described yet* |
| 46 | [Short theorems: `frameMatrix_mul_besselH`, `mem_besselFixer_of_mem_besselU0`, `mem_besselFixer_of_mem_besselH`, `mem_besselS_of_mem_besselFixer`](46-frameMatrix_mul_besselH-and-3-more.md) | theorems | 935–956 | — | — | ⬜ | *not described yet* |
| 47 | [`Filling.mem_besselS_iff_frameImage`](47-Filling.mem_besselS_iff_frameImage.md) | lemma | 959–981 | — | — | ⬜ | *not described yet* |
| 48 | [`besselS_le_normalizer_besselU`](48-besselS_le_normalizer_besselU.md) | lemma | 984–1004 | — | — | ⬜ | *not described yet* |
| 49 | [`simpleRootSum`](49-simpleRootSum.md) | def | 1007–1012 | — | — | ⬜ | *not described yet* |
| 50 | [`simpleRootSum_mul`](50-simpleRootSum_mul.md) | lemma | 1015–1031 | — | — | ⬜ | *not described yet* |
| 51 | [`mem_unitaryLevel_splitGram_iff`](51-mem_unitaryLevel_splitGram_iff.md) | lemma | 1034–1041 | — | — | ⬜ | *not described yet* |
| 52 | [`inv_mul_simpleRootSum_mem`](52-inv_mul_simpleRootSum_mem.md) | lemma | 1044–1057 | — | — | ⬜ | *not described yet* |
| 53 | [Short theorems: `simpleRootSum_eq_zero_of_mem_besselH`, `besselH_apply_eq_or`](53-simpleRootSum_eq_zero_of_mem_besselH-and-1-more.md) | theorems | 1060–1071 | — | — | ⬜ | *not described yet* |
| 54 | [`mem_unitaryLevel_of_besselU_mul`](54-mem_unitaryLevel_of_besselU_mul.md) | lemma | 1074–1107 | — | — | ⬜ | *not described yet* |
| 55 | [`div_mem_unitaryLevel_of_besselU_mul`](55-div_mem_unitaryLevel_of_besselU_mul.md) | lemma | 1110–1131 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Witt/WittTheorem.lean`](../../../Adelic/Witt/WittTheorem.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean`](../FloorMeasures.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/QuadricBlocks.lean`](../QuadricBlocks.lean/README.md) · [`src/New/Spanning/Frames/Lengths.lean`](../../../../New/Spanning/Frames/Lengths.lean/README.md)
<!-- /frag:index -->
