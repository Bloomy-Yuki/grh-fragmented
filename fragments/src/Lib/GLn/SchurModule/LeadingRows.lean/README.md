<!-- frag:readme file src/Lib/GLn/SchurModule/LeadingRows.lean -->
# `src/Lib/GLn/SchurModule/LeadingRows.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 541 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [LeadingRows.lean](../../../../../../src/Lib/GLn/SchurModule/LeadingRows.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`strictMono_append_natAdd`](02-strictMono_append_natAdd.md) | lemma | 52–70 | — | — | ⬜ | *not described yet* |
| 3 | [`le_val_of_increasingMap`](03-le_val_of_increasingMap.md) | lemma | 73–79 | — | — | ⬜ | *not described yet* |
| 4 | [`val_eq_of_forall_exists_val_eq`](04-val_eq_of_forall_exists_val_eq.md) | lemma | 82–95 | — | — | ⬜ | *not described yet* |
| 5 | [`flatColumns`](05-flatColumns.md) | abbrev | 98–108 | — | — | ⬜ | *not described yet* |
| 6 | [`leadingWedge`](06-leadingWedge.md) | def | 111–127 | — | — | ⬜ | *not described yet* |
| 7 | [`leadingWedge_castAdd`](07-leadingWedge_castAdd.md) | lemma | 130–137 | — | — | ⬜ | *not described yet* |
| 8 | [`leadingWedge_natAdd`](08-leadingWedge_natAdd.md) | lemma | 140–149 | — | — | ⬜ | *not described yet* |
| 9 | [`leadingWedge_injective`](09-leadingWedge_injective.md) | lemma | 152–161 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_range_leadingWedge`](10-mem_range_leadingWedge.md) | lemma | 164–205 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `positionEntry`, `topBlock`](11-positionEntry-and-1-more.md) | definitions | 208–222 | — | — | ⬜ | *not described yet* |
| 12 | [`eq_of_aeval_eq_of_isUnit_topBlock`](12-eq_of_aeval_eq_of_isUnit_topBlock.md) | lemma | 225–251 | — | — | ⬜ | *not described yet* |
| 13 | [`schurComplementArray`](13-schurComplementArray.md) | def | 255–264 | — | — | ⬜ | *not described yet* |
| 14 | [`det_positionEntry_append`](14-det_positionEntry_append.md) | lemma | 267–297 | — | — | ⬜ | *not described yet* |
| 15 | [`blockArray`](15-blockArray.md) | def | 300–308 | — | — | ⬜ | *not described yet* |
| 16 | [`leadingFactor`](16-leadingFactor.md) | def | 311–317 | — | — | ⬜ | *not described yet* |
| 17 | [`aeval_fillingPoly_leadingWedge`](17-aeval_fillingPoly_leadingWedge.md) | lemma | 320–361 | — | — | ⬜ | *not described yet* |
| 18 | [`aeval_fillingPoly_blockArray`](18-aeval_fillingPoly_blockArray.md) | lemma | 364–386 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_row_eq_of_aeval_blockArray_ne_zero`](19-exists_row_eq_of_aeval_blockArray_ne_zero.md) | lemma | 389–412 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_range_leadingWedge_of_aeval_blockArray_ne_zero`](20-mem_range_leadingWedge_of_aeval_blockArray_ne_zero.md) | lemma | 415–423 | — | — | ⬜ | *not described yet* |
| 21 | [`leadingWedgeMatrix`](21-leadingWedgeMatrix.md) | def | 426–432 | — | — | ⬜ | *not described yet* |
| 22 | [`sum_leadingWedgeMatrix_mulVec_smul`](22-sum_leadingWedgeMatrix_mulVec_smul.md) | lemma | 435–446 | — | — | ⬜ | *not described yet* |
| 23 | [`fillingMatrix_mulVec_weylEval_int`](23-fillingMatrix_mulVec_weylEval_int.md) | lemma | 449–457 | — | — | ⬜ | *not described yet* |
| 24 | [`leadingWedgeMatrix_mulVec_weylEval`](24-leadingWedgeMatrix_mulVec_weylEval.md) | lemma | 460–480 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_fillingMatrix_mulVec_eq_leadingWedgeMatrix_mulVec`](25-exists_fillingMatrix_mulVec_eq_leadingWedgeMatrix_mulVec.md) | lemma | 483–505 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_toPoly_eq_hookNumber_smul_leadingWedge`](26-exists_toPoly_eq_hookNumber_smul_leadingWedge.md) | theorem | 508–541 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/GramMatrix.lean`](../GramMatrix.lean/README.md)

**Used by files:** [`src/Lib/GLn/Branching/NormBound.lean`](../../Branching/NormBound.lean/README.md)
<!-- /frag:index -->
