<!-- frag:readme file src/Lib/Weil/Construction/FourierInversion.lean -->
# `src/Lib/Weil/Construction/FourierInversion.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 538 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [FourierInversion.lean](../../../../../../src/Lib/Weil/Construction/FourierInversion.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [`IsRepresentativeSystem`](02-IsRepresentativeSystem.md) | structure | 54–59 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `mk_eq_mk_iff_sub_mem`, `out`, `eq_of_sub_mem`, `exists_mem_iff_eq`, `card_eq_relIndex`](03-mk_eq_mk_iff_sub_mem-and-4-more.md) | theorems | 62–95 | — | — | ⬜ | *not described yet* |
| 4 | [`sum_add_left`](04-sum_add_left.md) | lemma | 98–107 | — | — | ⬜ | *not described yet* |
| 5 | [`sum_character`](05-sum_character.md) | lemma | 110–124 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_of_relIndex_ne_zero`](06-exists_of_relIndex_ne_zero.md) | lemma | 127–134 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `relIndex_map_nsmul_toAddSubgroup`, `ratShift_neg_ratShift`, `ratPhase_swap`, `IsThetaFunction.ratShift`](07-relIndex_map_nsmul_toAddSubgroup-and-3-more.md) | theorems | 137–166 | — | — | ⬜ | *not described yet* |
| 8 | [`IsThetaFunction.sum_signedShift`](08-IsThetaFunction.sum_signedShift.md) | lemma | 169–185 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `ne_zero_of_mul_star_eq`, `star_smul_idealLattice_le`, `idealLattice_le_inv_smul`](09-ne_zero_of_mul_star_eq-and-2-more.md) | theorems | 188–207 | — | — | ⬜ | *not described yet* |
| 10 | [`relIndex_star_smul_inv_smul`](10-relIndex_star_smul_inv_smul.md) | lemma | 210–224 | — | — | ⬜ | *not described yet* |
| 11 | [`relIndex_map_nsmul_idealLattice`](11-relIndex_map_nsmul_idealLattice.md) | lemma | 227–245 | — | — | ⬜ | *not described yet* |
| 12 | [`relIndex_mul_relIndex_idealLattice`](12-relIndex_mul_relIndex_idealLattice.md) | lemma | 248–258 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `exists_isRepresentativeSystem_inv_smul`, `exists_isRepresentativeSystem_star_smul`](13-exists_isRepresentativeSystem_inv_smul-and-1-more.md) | theorems | 261–278 | — | — | ⬜ | *not described yet* |
| 14 | [`sum_ratPhase_inv_smul`](14-sum_ratPhase_inv_smul.md) | lemma | 281–295 | — | — | ⬜ | *not described yet* |
| 15 | [`sum_ratPhase_star_smul`](15-sum_ratPhase_star_smul.md) | lemma | 298–310 | — | — | ⬜ | *not described yet* |
| 16 | [`card_representatives_inv_smul_eq_card_star_smul`](16-card_representatives_inv_smul_eq_card_star_smul.md) | lemma | 313–328 | — | — | ⬜ | *not described yet* |
| 17 | [`card_representatives_idealLattice`](17-card_representatives_idealLattice.md) | lemma | 331–349 | — | — | ⬜ | *not described yet* |
| 18 | [`IsThetaFunction.sum_ratShift_sum_signedShift`](18-IsThetaFunction.sum_ratShift_sum_signedShift.md) | lemma | 352–375 | — | — | ⬜ | *not described yet* |
| 19 | [`Space.exists_smul_entireTheta_vacElem_eq`](19-Space.exists_smul_entireTheta_vacElem_eq.md) | lemma | 377–405 | — | — | ⬜ | *not described yet* |
| 20 | [`Space.fourier_inversion`](20-Space.fourier_inversion.md) | theorem | 408–438 | — | — | ⬜ | *not described yet* |
| 21 | [`Space.exists_entireTheta_eq_of_isThetaFunction`](21-Space.exists_entireTheta_eq_of_isThetaFunction.md) | theorem | 441–460 | — | — | ⬜ | *not described yet* |
| 22 | [`Space.exists_fourier_coefficients`](22-Space.exists_fourier_coefficients.md) | theorem | 463–487 | — | — | ⬜ | *not described yet* |
| 23 | [`Space.exists_sum_finHeisenbergOp_apply_eq`](23-Space.exists_sum_finHeisenbergOp_apply_eq.md) | lemma | 490–515 | — | — | ⬜ | *not described yet* |
| 24 | [`Space.norm_mul_vacElem_le_one_of_eq_sum`](24-Space.norm_mul_vacElem_le_one_of_eq_sum.md) | lemma | 518–538 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Construction/ThetaDictionary.lean`](../ThetaDictionary.lean/README.md)

**Used by files:** [`src/New/Derivatives/Vacuum/TightFrames.lean`](../../../../New/Derivatives/Vacuum/TightFrames.lean/README.md)
<!-- /frag:index -->
