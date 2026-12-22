<!-- frag:readme file src/New/Determinant/Exchange/OneSquare.lean -->
# `src/New/Determinant/Exchange/OneSquare.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1091 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [OneSquare.lean](../../../../../../src/New/Determinant/Exchange/OneSquare.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`pairWeil_modDatum_single_mul_left`](02-pairWeil_modDatum_single_mul_left.md) | lemma | 61–74 | — | — | ⬜ | *not described yet* |
| 3 | [`pairWeil_modDatum_single_mul_right`](03-pairWeil_modDatum_single_mul_right.md) | lemma | 77–88 | — | — | ⬜ | *not described yet* |
| 4 | [`hasLeftInv_transpose_of_areMatched`](04-hasLeftInv_transpose_of_areMatched.md) | lemma | 91–100 | — | — | ⬜ | *not described yet* |
| 5 | [`hasLeftInv_of_areMatched`](05-hasLeftInv_of_areMatched.md) | lemma | 103–112 | — | — | ⬜ | *not described yet* |
| 6 | [`IsTameFor.exists_inv_rankTwist_inv`](06-IsTameFor.exists_inv_rankTwist_inv.md) | lemma | 115–125 | — | — | ⬜ | *not described yet* |
| 7 | [`integral_integral_sum_eq`](07-integral_integral_sum_eq.md) | lemma | 128–152 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_integrable_kernel_bound`](08-exists_integrable_kernel_bound.md) | lemma | 155–197 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_eq_mul_of_forall_polyVector`](09-exists_eq_mul_of_forall_polyVector.md) | lemma | 200–227 | — | — | ⬜ | *not described yet* |
| 10 | [`modKernel_single_sum_left`](10-modKernel_single_sum_left.md) | lemma | 230–259 | — | — | ⬜ | *not described yet* |
| 11 | [`modKernel_single_sum_right`](11-modKernel_single_sum_right.md) | lemma | 262–283 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `upIntegrand`, `downIntegrand`](12-upIntegrand-and-1-more.md) | definitions | 286–301 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `upIntegrand_add`, `upIntegrand_sub`](13-upIntegrand_add-and-1-more.md) | theorems | 304–318 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_upIntegrand_bound`](14-exists_upIntegrand_bound.md) | lemma | 321–344 | — | — | ⬜ | *not described yet* |
| 15 | [`integrable_upIntegrand`](15-integrable_upIntegrand.md) | lemma | 347–358 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_norm_integral_upIntegrand_sub_le`](16-exists_norm_integral_upIntegrand_sub_le.md) | lemma | 361–383 | — | — | ⬜ | *not described yet* |
| 17 | [`integrable_downIntegrand`](17-integrable_downIntegrand.md) | lemma | 386–406 | — | — | ⬜ | *not described yet* |
| 18 | [`integral_upIntegrand`](18-integral_upIntegrand.md) | lemma | 409–439 | — | — | ⬜ | *not described yet* |
| 19 | [`integral_downIntegrand`](19-integral_downIntegrand.md) | lemma | 442–472 | — | — | ⬜ | *not described yet* |
| 20 | [`integral_sum_upIntegrand_eq_mul`](20-integral_sum_upIntegrand_eq_mul.md) | lemma | 475–496 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_integral_upIntegrand_eq_mul_integral_lift`](21-exists_integral_upIntegrand_eq_mul_integral_lift.md) | lemma | 499–572 | — | — | ⬜ | *not described yet* |
| 22 | [`pairTransposedLift_comp_pairLift_mul`](22-pairTransposedLift_comp_pairLift_mul.md) | lemma | 575–612 | — | — | ⬜ | *not described yet* |
| 23 | [`pairLift_comp_pairTransposedLift_mul`](23-pairLift_comp_pairTransposedLift_mul.md) | lemma | 615–653 | — | — | ⬜ | *not described yet* |
| 24 | [`integral_transposedLift_mul_transposedLift`](24-integral_transposedLift_mul_transposedLift.md) | lemma | 656–675 | — | — | ⬜ | *not described yet* |
| 25 | [`integral_integral_sum_downIntegrand`](25-integral_integral_sum_downIntegrand.md) | lemma | 678–711 | — | — | ⬜ | *not described yet* |
| 26 | [`ne_zero_of_norm_sq_eq`](26-ne_zero_of_norm_sq_eq.md) | lemma | 714–716 | — | — | ⬜ | *not described yet* |
| 27 | [`IsSquare`](27-IsSquare.md) | structure | 719–760 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_sum_pairLift_comp_pairTransposedLift_eq_smul`](28-exists_sum_pairLift_comp_pairTransposedLift_eq_smul.md) | theorem | 763–890 | — | — | ⬜ | *not described yet* |
| 29 | [`equivariant_and_exists_sum_eq_of_areMatched`](29-equivariant_and_exists_sum_eq_of_areMatched.md) | theorem | 893–988 | — | — | ⬜ | *not described yet* |
| 30 | [`one_square_identity_of_isEdgeFamily`](30-one_square_identity_of_isEdgeFamily.md) | lemma | 991–1091 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Seesaw.lean`](../../../../Lib/Weil/Seesaw.lean/README.md) · [`src/New/Determinant/Chain/SquareLaw.lean`](../../Chain/SquareLaw.lean/README.md) · [`src/New/Determinant/Exchange/TheoremForPartners.lean`](../TheoremForPartners.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/Turns.lean`](../../AuxiliaryForms/Turns.lean/README.md) · [`src/New/Determinant/Chain/ChainNorms.lean`](../../Chain/ChainNorms.lean/README.md)
<!-- /frag:index -->
