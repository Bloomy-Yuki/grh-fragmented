<!-- frag:readme file src/New/Spanning/SecondMoment/FewTranslates.lean -->
# `src/New/Spanning/SecondMoment/FewTranslates.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 597 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [FewTranslates.lean](../../../../../../src/New/Spanning/SecondMoment/FewTranslates.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–38 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `IsSpread`, `hilbertSchmidtVector`, `hilbertSchmidtNorm`](02-IsSpread-and-2-more.md) | definitions | 41–70 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `hilbertSchmidtNorm_nonneg`, `inner_hilbertSchmidtVector`, `hilbertSchmidtNorm_sq_eq_trace`, `hilbertSchmidtNorm_sq_eq_sum`, `hilbertSchmidtNorm_sq_eq_sum_entries`, `hilbertSchmidtNorm_adjoint`](03-hilbertSchmidtNorm_nonneg-and-5-more.md) | theorems | 73–113 | — | — | ⬜ | *not described yet* |
| 4 | [`hilbertSchmidtNorm_le_of_norm_le`](04-hilbertSchmidtNorm_le_of_norm_le.md) | lemma | 116–123 | — | — | ⬜ | *not described yet* |
| 5 | [`orthoProj`](05-orthoProj.md) | def | 126–127 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `adjoint_orthoProj`, `orthoProj_comp_self`](06-adjoint_orthoProj-and-1-more.md) | theorems | 130–135 | — | — | ⬜ | *not described yet* |
| 7 | [`hilbertSchmidtNorm_orthoProj_sq`](07-hilbertSchmidtNorm_orthoProj_sq.md) | lemma | 138–145 | — | — | ⬜ | *not described yet* |
| 8 | [`hilbertSchmidtNorm_comp_orthoProj_le`](08-hilbertSchmidtNorm_comp_orthoProj_le.md) | lemma | 148–152 | — | — | ⬜ | *not described yet* |
| 9 | [`hilbertSchmidtNorm_orthoProj_comp_sq`](09-hilbertSchmidtNorm_orthoProj_comp_sq.md) | lemma | 155–165 | — | — | ⬜ | *not described yet* |
| 10 | [`IsNearIsometry`](10-IsNearIsometry.md) | def | 168–171 | — | — | ⬜ | *not described yet* |
| 11 | [`isNearIsometry_of_hilbertSchmidtNorm_le`](11-isNearIsometry_of_hilbertSchmidtNorm_le.md) | lemma | 174–207 | — | — | ⬜ | *not described yet* |
| 12 | [`IsNearIsometry.mono`](12-IsNearIsometry.mono.md) | lemma | 210–214 | — | — | ⬜ | *not described yet* |
| 13 | [`IsNearIsometry.finrank_range_pos`](13-IsNearIsometry.finrank_range_pos.md) | lemma | 217–226 | — | — | ⬜ | *not described yet* |
| 14 | [`norm_sq_eq_add_of_isSymmetricProjection`](14-norm_sq_eq_add_of_isSymmetricProjection.md) | lemma | 229–236 | — | — | ⬜ | *not described yet* |
| 15 | [`hilbertSchmidtNorm_one_sub_mul_comp_sq_le`](15-hilbertSchmidtNorm_one_sub_mul_comp_sq_le.md) | lemma | 239–260 | — | — | ⬜ | *not described yet* |
| 16 | [`IsNearIsometry.proj_comp`](16-IsNearIsometry.proj_comp.md) | lemma | 263–281 | — | — | ⬜ | *not described yet* |
| 17 | [`adjoint_rep_of_unitary`](17-adjoint_rep_of_unitary.md) | lemma | 284–289 | — | — | ⬜ | *not described yet* |
| 18 | [`inner_hilbertSchmidtVector_translate`](18-inner_hilbertSchmidtVector_translate.md) | lemma | 292–313 | — | — | ⬜ | *not described yet* |
| 19 | [`sq_sum_hilbertSchmidtNorm_orthoProj_comp_le`](19-sq_sum_hilbertSchmidtNorm_orthoProj_comp_le.md) | lemma | 316–345 | — | — | ⬜ | *not described yet* |
| 20 | [`isSpread_of_second_moment`](20-isSpread_of_second_moment.md) | theorem | 348–418 | — | — | ⬜ | *not described yet* |
| 21 | [`finrank_sup_range_add_finrank_comap`](21-finrank_sup_range_add_finrank_comap.md) | lemma | 421–436 | — | — | ⬜ | *not described yet* |
| 22 | [`IsSpread.exists_codim_le`](22-IsSpread.exists_codim_le.md) | lemma | 439–467 | — | — | ⬜ | *not described yet* |
| 23 | [`IsSpread.exists_codim_le_max`](23-IsSpread.exists_codim_le_max.md) | lemma | 470–513 | — | — | ⬜ | *not described yet* |
| 24 | [`IsSpread.exists_few_le_finrank_iSup_range`](24-IsSpread.exists_few_le_finrank_iSup_range.md) | theorem | 516–561 | — | — | ⬜ | *not described yet* |
| 25 | [`finrank_biSup_map_le`](25-finrank_biSup_map_le.md) | lemma | 564–577 | — | — | ⬜ | *not described yet* |
| 26 | [`finrank_biSup_range_le`](26-finrank_biSup_range_le.md) | lemma | 580–597 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../../../Lib/Shimura/Uniformisation/HolomorphicFamilies.lean/README.md) · [`src/New/Spanning/SecondMoment/PositiveType.lean`](../PositiveType.lean/README.md)

**Used by files:** [`src/New/Spanning/Unfolding/Moments.lean`](../../Unfolding/Moments.lean/README.md)
<!-- /frag:index -->
