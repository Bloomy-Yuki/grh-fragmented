<!-- frag:readme file src/Lib/CM/GoodReduction.lean -->
# `src/Lib/CM/GoodReduction.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 889 · **Fragments:** 42 · **Reviewed:** 0/42 · **Source:** [GoodReduction.lean](../../../../../src/Lib/CM/GoodReduction.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`CMLattice.latticeModule`](02-CMLattice.latticeModule.md) | def | 69–73 | — | — | ⬜ | *not described yet* |
| 3 | [`QuadField.scaledIdeal`](03-QuadField.scaledIdeal.md) | def | 76–87 | — | — | ⬜ | *not described yet* |
| 4 | [`QuadField.mem_scaledIdeal`](04-QuadField.mem_scaledIdeal.md) | lemma | 90–96 | — | — | ⬜ | *not described yet* |
| 5 | [`QuadField.linearIndependent_mul_basis`](05-QuadField.linearIndependent_mul_basis.md) | lemma | 98–117 | — | — | ⬜ | *not described yet* |
| 6 | [`QuadField.not_lattice_le_comap_half`](06-QuadField.not_lattice_le_comap_half.md) | lemma | 120–137 | — | — | ⬜ | *not described yet* |
| 7 | [`weierstrassP_mul_eq_of_mul_mem_iff`](07-weierstrassP_mul_eq_of_mul_mem_iff.md) | lemma | 140–147 | — | — | ⬜ | *not described yet* |
| 8 | [`g₂_eq_of_mul_mem_iff`](08-g2_eq_of_mul_mem_iff.md) | lemma | 150–156 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_mem_lattice_quadGen_mul_half_notMem`](09-exists_mem_lattice_quadGen_mul_half_notMem.md) | lemma | 159–171 | — | — | ⬜ | *not described yet* |
| 10 | [`QuadField.exists_cmLattice_latticeModule_eq_scaledIdeal`](10-QuadField.exists_cmLattice_latticeModule_eq_scaledIdeal.md) | lemma | 174–227 | — | — | ⬜ | *not described yet* |
| 11 | [`QuadField.exists_eq_scaledIdeal_mul_of_mk_eq_one`](11-QuadField.exists_eq_scaledIdeal_mul_of_mk_eq_one.md) | lemma | 230–241 | — | — | ⬜ | *not described yet* |
| 12 | [`CMLattice.exists_latticeModule_eq_scaledIdeal`](12-CMLattice.exists_latticeModule_eq_scaledIdeal.md) | lemma | 244–263 | — | — | ⬜ | *not described yet* |
| 13 | [`CMLattice.exists_latticeModule_eq_scaledIdeal_mul`](13-CMLattice.exists_latticeModule_eq_scaledIdeal_mul.md) | lemma | 266–274 | — | — | ⬜ | *not described yet* |
| 14 | [`QuadField.latticeEquiv`](14-QuadField.latticeEquiv.md) | def | 277–284 | — | — | ⬜ | *not described yet* |
| 15 | [`QuadField.area_eq_of_eq_scaledIdeal`](15-QuadField.area_eq_of_eq_scaledIdeal.md) | lemma | 287–319 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `IsOrderTwo`, `scaledDisc`](16-IsOrderTwo-and-1-more.md) | definitions | 322–347 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `deriv_derivWeierstrassP_eq_sumInvPow`, `weierstrassP_congr`, `scaledDisc_congr`, `IsOrderTwo.weierstrassP_cubic_eq_zero`](17-deriv_derivWeierstrassP_eq_sumInvPow-and-3-more.md) | theorems | 350–369 | — | — | ⬜ | *not described yet* |
| 18 | [`IsOrderTwo.weierstrassP_ne`](18-IsOrderTwo.weierstrassP_ne.md) | lemma | 372–380 | — | — | ⬜ | *not described yet* |
| 19 | [`IsOrderTwo.sum_eq_zero_and_deriv_derivWeierstrassP_eq`](19-IsOrderTwo.sum_eq_zero_and_deriv_derivWeierstrassP_eq.md) | lemma | 383–402 | — | — | ⬜ | *not described yet* |
| 20 | [`IsOrderTwo.scaledDisc_eq`](20-IsOrderTwo.scaledDisc_eq.md) | lemma | 405–416 | — | — | ⬜ | *not described yet* |
| 21 | [`IsOrderTwo.scaledDisc_sum_prod`](21-IsOrderTwo.scaledDisc_sum_prod.md) | lemma | 419–433 | — | — | ⬜ | *not described yet* |
| 22 | [`sumInvPow_four_of_two_cosets`](22-sumInvPow_four_of_two_cosets.md) | lemma | 436–460 | — | — | ⬜ | *not described yet* |
| 23 | [`deriv_derivWeierstrassP_of_two_cosets`](23-deriv_derivWeierstrassP_of_two_cosets.md) | lemma | 463–471 | — | — | ⬜ | *not described yet* |
| 24 | [`g₂_eq_of_two_cosets`](24-g2_eq_of_two_cosets.md) | lemma | 474–483 | — | — | ⬜ | *not described yet* |
| 25 | [`IsOrderTwo.scaledDisc_mul_of_isogeny`](25-IsOrderTwo.scaledDisc_mul_of_isogeny.md) | lemma | 486–534 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_sub_le_one`](26-norm_sub_le_one.md) | lemma | 537–545 | — | — | ⬜ | *not described yet* |
| 27 | [`norm_sq_eq_of_norm_add_le_one`](27-norm_sq_eq_of_norm_add_le_one.md) | lemma | 548–557 | — | — | ⬜ | *not described yet* |
| 28 | [`norm_le_one_of_cycle`](28-norm_le_one_of_cycle.md) | lemma | 560–585 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `isOrderTwo_t`, `scaledDisc_t`, `one_sub_eq_quadGen_or_conj`, `mem_quadInt_of_eq_quadGen_or_conj`](29-isOrderTwo_t-and-3-more.md) | theorems | 588–613 | — | — | ⬜ | *not described yet* |
| 30 | [`isOrderTwo_mul_t`](30-isOrderTwo_mul_t.md) | lemma | 616–624 | — | — | ⬜ | *not described yet* |
| 31 | [`scaledDisc_sum_prod`](31-scaledDisc_sum_prod.md) | lemma | 627–635 | — | — | ⬜ | *not described yet* |
| 32 | [`halfIdeal`](32-halfIdeal.md) | def | 638–643 | — | — | ⬜ | *not described yet* |
| 33 | [`mul_mem_iff_of_halfIdeal`](33-mul_mem_iff_of_halfIdeal.md) | lemma | 646–673 | — | — | ⬜ | *not described yet* |
| 34 | [`scaledDisc_two_isogeny`](34-scaledDisc_two_isogeny.md) | lemma | 676–706 | — | — | ⬜ | *not described yet* |
| 35 | [`IsInClass`](35-IsInClass.md) | def | 709–712 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_forall_isInClass`](36-exists_forall_isInClass.md) | lemma | 715–731 | — | — | ⬜ | *not described yet* |
| 37 | [`IsInClass.exists_eq_scaledIdeal_mul`](37-IsInClass.exists_eq_scaledIdeal_mul.md) | lemma | 734–758 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_class_scaledDisc_mul`](38-exists_class_scaledDisc_mul.md) | lemma | 761–777 | — | — | ⬜ | *not described yet* |
| 39 | [`norm_scaledDisc_le_one`](39-norm_scaledDisc_le_one.md) | lemma | 780–820 | — | — | ⬜ | *not described yet* |
| 40 | [`prod_scaledDisc_t`](40-prod_scaledDisc_t.md) | lemma | 823–849 | — | — | ⬜ | *not described yet* |
| 41 | [`norm_disc_eq_one`](41-norm_disc_eq_one.md) | lemma | 852–872 | — | — | ⬜ | *not described yet* |
| 42 | [`norm_lt_one_of_eq_mul_add_mul`](42-norm_lt_one_of_eq_mul_add_mul.md) | lemma | 875–889 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/Sigma/ThetaSections.lean`](../Sigma/ThetaSections.lean/README.md)

**Used by files:** [`src/Lib/CM/ConjugateCurve.lean`](../ConjugateCurve.lean/README.md) · [`src/Lib/CM/FiniteLattices.lean`](../FiniteLattices.lean/README.md) · [`src/Lib/CM/Integrality/TorsionValues.lean`](../Integrality/TorsionValues.lean/README.md)
<!-- /frag:index -->
