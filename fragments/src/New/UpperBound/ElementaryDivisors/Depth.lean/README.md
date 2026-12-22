<!-- frag:readme file src/New/UpperBound/ElementaryDivisors/Depth.lean -->
# `src/New/UpperBound/ElementaryDivisors/Depth.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 853 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [Depth.lean](../../../../../../src/New/UpperBound/ElementaryDivisors/Depth.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`deepIndicator_eq_zero_or_eq_one`](02-deepIndicator_eq_zero_or_eq_one.md) | theorem | 58–60 | — | — | ⬜ | *not described yet* |
| 3 | [`sum_deepIndicator`](03-sum_deepIndicator.md) | theorem | 63–78 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_div_two_eq_and_isEven_sub`](04-exists_div_two_eq_and_isEven_sub.md) | theorem | 81–89 | — | — | ⬜ | *not described yet* |
| 5 | [`residue_eq_of_embedding_eq`](05-residue_eq_of_embedding_eq.md) | theorem | 92–98 | — | — | ⬜ | *not described yet* |
| 6 | [`deepOrder`](06-deepOrder.md) | def | 101–108 | — | — | ⬜ | *not described yet* |
| 7 | [`prod_deepOrder_le`](07-prod_deepOrder_le.md) | theorem | 111–131 | — | — | ⬜ | *not described yet* |
| 8 | [`letterRep_mulVec_eq_zero_of_mem_deepForms`](08-letterRep_mulVec_eq_zero_of_mem_deepForms.md) | theorem | 134–141 | — | — | ⬜ | *not described yet* |
| 9 | [`map_polyOfCoeffs_mem_pow_of_mem_deepForms`](09-map_polyOfCoeffs_mem_pow_of_mem_deepForms.md) | theorem | 144–168 | — | — | ⬜ | *not described yet* |
| 10 | [`specializeShallow`](10-specializeShallow.md) | def | 171–177 | — | — | ⬜ | *not described yet* |
| 11 | [`specializeShallow_injective`](11-specializeShallow_injective.md) | theorem | 180–190 | — | — | ⬜ | *not described yet* |
| 12 | [`specializeShallow_polyOfCoeffs_ne_zero`](12-specializeShallow_polyOfCoeffs_ne_zero.md) | theorem | 193–201 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_eq_of_mem_support_specializeShallow`](13-exists_eq_of_mem_support_specializeShallow.md) | theorem | 204–227 | — | — | ⬜ | *not described yet* |
| 14 | [`_root_.New.det_X_pow_ne_zero`](14-_root_.New.det_X_pow_ne_zero.md) | lemma | 230–260 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `entryRow`, `entryCol`, `entryCoeff`, `lowPowerForms`](15-entryRow-and-3-more.md) | definitions | 263–306 | — | — | ⬜ | *not described yet* |
| 16 | [`single_mem_lowPowerForms_of_ne_zero`](16-single_mem_lowPowerForms_of_ne_zero.md) | lemma | 309–352 | — | — | ⬜ | *not described yet* |
| 17 | [`single_zero_mem_lowPowerForms`](17-single_zero_mem_lowPowerForms.md) | lemma | 355–384 | — | — | ⬜ | *not described yet* |
| 18 | [`mem_lowPowerForms`](18-mem_lowPowerForms.md) | lemma | 387–396 | — | — | ⬜ | *not described yet* |
| 19 | [`entryFormValue`](19-entryFormValue.md) | def | 399–405 | — | — | ⬜ | *not described yet* |
| 20 | [`entryFormValue_pow`](20-entryFormValue_pow.md) | lemma | 408–427 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_specializeShallow_polyAction_X_eq_sub`](21-exists_specializeShallow_polyAction_X_eq_sub.md) | lemma | 430–490 | — | — | ⬜ | *not described yet* |
| 22 | [`_root_.New.exists_eval_eq_dotProduct_of_mem_span`](22-_root_.New.exists_eval_eq_dotProduct_of_mem_span.md) | lemma | 493–526 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_eval_entryFormValue_eq_dotProduct`](23-exists_eval_entryFormValue_eq_dotProduct.md) | lemma | 529–552 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_eval_entryFormValue_eq_pow_deepOrder`](24-exists_eval_entryFormValue_eq_pow_deepOrder.md) | lemma | 555–584 | — | — | ⬜ | *not described yet* |
| 25 | [`entryFormValue_injective`](25-entryFormValue_injective.md) | lemma | 587–610 | — | — | ⬜ | *not described yet* |
| 26 | [`specializeShallow_polyOfCoeffs_mem_vanishingIdeal_pow`](26-specializeShallow_polyOfCoeffs_mem_vanishingIdeal_pow.md) | lemma | 613–648 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_le_weight_of_mem_deepForms`](27-exists_le_weight_of_mem_deepForms.md) | theorem | 651–707 | — | — | ⬜ | *not described yet* |
| 28 | [`New.FrobeniusCycle.divisorConstant`](28-New.FrobeniusCycle.divisorConstant.md) | def | 710–723 | — | — | ⬜ | *not described yet* |
| 29 | [`New.FrobeniusCycle.divisorConstant_map`](29-New.FrobeniusCycle.divisorConstant_map.md) | lemma | 726–731 | — | — | ⬜ | *not described yet* |
| 30 | [`New.mul_sum_exponentOf`](30-New.mul_sum_exponentOf.md) | lemma | 734–758 | — | — | ⬜ | *not described yet* |
| 31 | [`New.finrank_le_card_of_forall_exists_ne_zero`](31-New.finrank_le_card_of_forall_exists_ne_zero.md) | lemma | 761–773 | — | — | ⬜ | *not described yet* |
| 32 | [`New.FrobeniusCycle.sum_deepIndicator_div_le`](32-New.FrobeniusCycle.sum_deepIndicator_div_le.md) | lemma | 776–802 | — | — | ⬜ | *not described yet* |
| 33 | [`New.FrobeniusCycle.sum_finrank_deepForms_le`](33-New.FrobeniusCycle.sum_finrank_deepForms_le.md) | lemma | 805–853 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/MultivariatePolynomials.lean`](../../../../Lib/General/Algebra/MultivariatePolynomials.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/TwistingData.lean`](../TwistingData.lean/README.md)

**Used by files:** [`src/New/UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean`](../ElementaryDivisorTheorem.lean/README.md)
<!-- /frag:index -->
