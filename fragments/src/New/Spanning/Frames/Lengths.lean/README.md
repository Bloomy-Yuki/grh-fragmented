<!-- frag:readme file src/New/Spanning/Frames/Lengths.lean -->
# `src/New/Spanning/Frames/Lengths.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 710 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [Lengths.lean](../../../../../../src/New/Spanning/Frames/Lengths.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–103 | — | — | ⬜ | *not described yet* |
| 2 | [`Size`](02-Size.md) | structure | 106–132 | — | — | ⬜ | *not described yet* |
| 3 | [`weylRatio`](03-weylRatio.md) | def | 135–141 | — | — | ⬜ | *not described yet* |
| 4 | [`coe_weylRatio`](04-coe_weylRatio.md) | lemma | 144–175 | — | — | ⬜ | *not described yet* |
| 5 | [`weylRatio_inv`](05-weylRatio_inv.md) | lemma | 178–179 | — | — | ⬜ | *not described yet* |
| 6 | [`card_subtype_succ_le_floorOf_eq`](06-card_subtype_succ_le_floorOf_eq.md) | lemma | 182–191 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `IsOrthogonalBelow`, `CongrBelow`](07-IsOrthogonalBelow-and-1-more.md) | definitions | 194–212 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `le_level_eStar`, `exists_eq_inl_of_level_lt`, `CongrBelow.refl`, `CongrBelow.symm`, `CongrBelow.trans`, `CongrBelow.apply_eStar`, `IsOrthogonalBelow.of_congrBelow`, `IsOrthogonalBelow.smul`, `CongrBelow.smul`, `IsOrthogonalBelow.mulVec`](08-le_level_eStar-and-9-more.md) | theorems | 215–284 | — | — | ⬜ | *not described yet* |
| 9 | [`CongrBelow.mulVec`](09-CongrBelow.mulVec.md) | lemma | 287–307 | — | — | ⬜ | *not described yet* |
| 10 | [`IsOrthogonalBelow.congrBelow_mulVec`](10-IsOrthogonalBelow.congrBelow_mulVec.md) | lemma | 310–317 | — | — | ⬜ | *not described yet* |
| 11 | [`CongrBelow.form_eq_left`](11-CongrBelow.form_eq_left.md) | lemma | 320–331 | — | — | ⬜ | *not described yet* |
| 12 | [`CongrBelow.form_eq_right`](12-CongrBelow.form_eq_right.md) | lemma | 334–347 | — | — | ⬜ | *not described yet* |
| 13 | [`CongrBelow.sub_smul`](13-CongrBelow.sub_smul.md) | lemma | 350–371 | — | — | ⬜ | *not described yet* |
| 14 | [`CongrBelow.form_sub_form`](14-CongrBelow.form_sub_form.md) | lemma | 374–400 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `vecsOfSize`, `HasMatrixSize`, `LengthLeAt`, `InducedLengthLe`, `IsBalanced`, `AgreesModulo`, `GaugesDifferLe`, `HasShortDual`, `IsHead`](15-vecsOfSize-and-8-more.md) | definitions | 403–464 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `IsHead.star_head`, `mem_ofSize_mono`, `neg_mem_ofSize`, `star_mem_ofSize`, `neg_one_pow_mul_mem_ofSize`](16-IsHead.star_head-and-4-more.md) | theorems | 467–495 | — | — | ⬜ | *not described yet* |
| 17 | [`sum_fin_mem_ofSize`](17-sum_fin_mem_ofSize.md) | lemma | 498–505 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `sub_mem_ofSize`, `HasMatrixSize.mono`, `HasMatrixSize.one`, `HasMatrixSize.sub`, `hasMatrixSize_splitGram`](18-sub_mem_ofSize-and-4-more.md) | theorems | 508–531 | — | — | ⬜ | *not described yet* |
| 19 | [`dotProduct_mem_ofSize`](19-dotProduct_mem_ofSize.md) | lemma | 534–543 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `HasMatrixSize.mulVec`, `HasMatrixSize.mul`, `mem_vecsOfSize_mono`, `smul_mem_vecsOfSize`, `sub_mem_vecsOfSize`, `single_mem_vecsOfSize`, `lengthLeAt_one_iff`, `lengthLeAt_mulVec_iff`, `form_mem_ofSize`](20-HasMatrixSize.mulVec-and-8-more.md) | theorems | 546–599 | — | — | ⬜ | *not described yet* |
| 21 | [`form_sub_form_mem_ofSize`](21-form_sub_form_mem_ofSize.md) | lemma | 602–628 | — | — | ⬜ | *not described yet* |
| 22 | [`det_mem_ofSize`](22-det_mem_ofSize.md) | lemma | 631–648 | — | — | ⬜ | *not described yet* |
| 23 | [`det_mem_ofSize_of_last_row`](23-det_mem_ofSize_of_last_row.md) | lemma | 651–671 | — | — | ⬜ | *not described yet* |
| 24 | [`adjoint_apply_mem_ofSize`](24-adjoint_apply_mem_ofSize.md) | lemma | 674–694 | — | — | ⬜ | *not described yet* |
| 25 | [`HasMatrixSize.inv`](25-HasMatrixSize.inv.md) | lemma | 697–710 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean`](../../../../Lib/DiscreteSeries/Bruhat/FloorGroups.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/Levels.lean`](../Levels.lean/README.md) · [`src/New/Spanning/Frames/TwoGauges.lean`](../TwoGauges.lean/README.md)
<!-- /frag:index -->
