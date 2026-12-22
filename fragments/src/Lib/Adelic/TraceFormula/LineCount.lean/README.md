<!-- frag:readme file src/Lib/Adelic/TraceFormula/LineCount.lean -->
# `src/Lib/Adelic/TraceFormula/LineCount.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 362 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [LineCount.lean](../../../../../../src/Lib/Adelic/TraceFormula/LineCount.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–30 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `prop_lt_iff_not_and`, `mem_parabolic_iff_blockTriangular`, `mem_parabolic_ne`, `mem_parabolic_eq`](02-prop_lt_iff_not_and-and-3-more.md) | theorems | 33–66 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_eq_smul_single_iff`](03-exists_eq_smul_single_iff.md) | lemma | 69–75 | — | — | ⬜ | *not described yet* |
| 4 | [`inv_mul_mem_parabolic_ne`](04-inv_mul_mem_parabolic_ne.md) | lemma | 78–90 | — | — | ⬜ | *not described yet* |
| 5 | [`mul_inv_mem_parabolic_eq`](05-mul_inv_mem_parabolic_eq.md) | lemma | 93–105 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `diag_ne_zero_of_col`, `diag_ne_zero_of_row`, `det_updateCol_one`, `det_updateRow_one`, `exists_col_eq`](06-diag_ne_zero_of_col-and-4-more.md) | theorems | 108–134 | — | — | ⬜ | *not described yet* |
| 7 | [`card_fiber_mul_card`](07-card_fiber_mul_card.md) | lemma | 137–145 | — | — | ⬜ | *not described yet* |
| 8 | [`card_forms_missing_line`](08-card_forms_missing_line.md) | lemma | 148–156 | — | — | ⬜ | *not described yet* |
| 9 | [`card_forms_taking_one_at_two_vectors_mul_sq`](09-card_forms_taking_one_at_two_vectors_mul_sq.md) | lemma | 159–175 | — | — | ⬜ | *not described yet* |
| 10 | [`card_line`](10-card_line.md) | lemma | 178–185 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `sum_forms_sum_eq_sum_card_smul`, `card_forms_eq_zero_of_ne_single`](11-sum_forms_sum_eq_sum_card_smul-and-1-more.md) | theorems | 188–202 | — | — | ⬜ | *not described yet* |
| 12 | [`sum_ne_zero_eq_smul_add_sum_compl_line`](12-sum_ne_zero_eq_smul_add_sum_compl_line.md) | lemma | 205–225 | — | — | ⬜ | *not described yet* |
| 13 | [`sum_sum_dotProduct_eq_one_eq_smul`](13-sum_sum_dotProduct_eq_one_eq_smul.md) | lemma | 228–274 | — | — | ⬜ | *not described yet* |
| 14 | [`KeepsLine`](14-KeepsLine.md) | structure | 277–291 | — | — | ⬜ | *not described yet* |
| 15 | [`KeepsLine.mul_apply_self`](15-KeepsLine.mul_apply_self.md) | lemma | 294–299 | — | — | ⬜ | *not described yet* |
| 16 | [`KeepsLine.mul`](16-KeepsLine.mul.md) | lemma | 302–318 | — | — | ⬜ | *not described yet* |
| 17 | [`det_eq_mul_det_block`](17-det_eq_mul_det_block.md) | lemma | 321–329 | — | — | ⬜ | *not described yet* |
| 18 | [`keepsLine_of_mem_parabolic`](18-keepsLine_of_mem_parabolic.md) | lemma | 332–339 | — | — | ⬜ | *not described yet* |
| 19 | [`KeepsLine.rootMultiplicity_charpoly`](19-KeepsLine.rootMultiplicity_charpoly.md) | lemma | 342–362 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Groups/BesselGroups.lean`](../../../General/Groups/BesselGroups.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/LineStabiliser.lean`](../LineStabiliser.lean/README.md)
<!-- /frag:index -->
