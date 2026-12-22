<!-- frag:readme file src/New/Derivatives/Field/WeilData.lean -->
# `src/New/Derivatives/Field/WeilData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 596 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [WeilData.lean](../../../../../../src/New/Derivatives/Field/WeilData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `smul_eq_self_iff_eq_one`, `q_eq_of_modEq_one`](02-smul_eq_self_iff_eq_one-and-1-more.md) | theorems | 58–74 | — | — | ⬜ | *not described yet* |
| 3 | [`star_mem_iff_notMem`](03-star_mem_iff_notMem.md) | lemma | 77–93 | — | — | ⬜ | *not described yet* |
| 4 | [`intValuation_eq_of_mul_star`](04-intValuation_eq_of_mul_star.md) | lemma | 96–113 | — | — | ⬜ | *not described yet* |
| 5 | [`eq_of_smul_eq_or_smul_eq_star`](05-eq_of_smul_eq_or_smul_eq_star.md) | lemma | 116–130 | — | — | ⬜ | *not described yet* |
| 6 | [`nonempty_infinitePlace_equiv_finPlace`](06-nonempty_infinitePlace_equiv_finPlace.md) | lemma | 133–180 | — | — | ⬜ | *not described yet* |
| 7 | [`diagonalAtPlaces`](07-diagonalAtPlaces.md) | def | 183–204 | — | — | ⬜ | *not described yet* |
| 8 | [`diagonalAtPlaces_eq`](08-diagonalAtPlaces_eq.md) | lemma | 207–209 | — | — | ⬜ | *not described yet* |
| 9 | [`diagonalAtPlaces_apply`](09-diagonalAtPlaces_apply.md) | lemma | 212–219 | — | — | ⬜ | *not described yet* |
| 10 | [`valuation_map_relDifferentGen`](10-valuation_map_relDifferentGen.md) | lemma | 222–244 | — | — | ⬜ | *not described yet* |
| 11 | [`valuation_star_relDifferentGen`](11-valuation_star_relDifferentGen.md) | lemma | 247–253 | — | — | ⬜ | *not described yet* |
| 12 | [`betaKInE_mem_or_star_mem`](12-betaKInE_mem_or_star_mem.md) | lemma | 256–270 | — | — | ⬜ | *not described yet* |
| 13 | [`α`](13-fragment.md) | def | 273–278 | — | — | ⬜ | *not described yet* |
| 14 | [`alpha_apply`](14-alpha_apply.md) | lemma | 281–287 | — | — | ⬜ | *not described yet* |
| 15 | [`inv_alpha_apply`](15-inv_alpha_apply.md) | lemma | 290–296 | — | — | ⬜ | *not described yet* |
| 16 | [`inv_alpha_mem`](16-inv_alpha_mem.md) | lemma | 299–303 | — | — | ⬜ | *not described yet* |
| 17 | [`v_alpha_apply`](17-v_alpha_apply.md) | lemma | 306–314 | — | — | ⬜ | *not described yet* |
| 18 | [`v_star_alpha_apply`](18-v_star_alpha_apply.md) | lemma | 317–324 | — | — | ⬜ | *not described yet* |
| 19 | [`v_alpha_mul_star_mul_relDifferentGen`](19-v_alpha_mul_star_mul_relDifferentGen.md) | lemma | 327–349 | — | — | ⬜ | *not described yet* |
| 20 | [`q₁_mul_alpha_mem`](20-q1_mul_alpha_mem.md) | lemma | 352–368 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `twelve_dvd_q₁`, `norm_zeta_pow_eq_one`](21-twelve_dvd_q1-and-1-more.md) | theorems | 371–380 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_zeta_sub_one_eq_one`](22-norm_zeta_sub_one_eq_one.md) | lemma | 383–398 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_unit_prod_phi_eq_one_and_mul_star_eq`](23-exists_unit_prod_phi_eq_one_and_mul_star_eq.md) | lemma | 401–429 | — | — | ⬜ | *not described yet* |
| 24 | [`v_neg_inv_sqrtNegDInE_mul_alpha_mul_star`](24-v_neg_inv_sqrtNegDInE_mul_alpha_mul_star.md) | lemma | 432–454 | — | — | ⬜ | *not described yet* |
| 25 | [`instWeilDataE`](25-instWeilDataE.md) | instance | 457–468 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `weilData_j_eq`, `phi_weilData_j`, `traceOne_eq_betaKInE`](26-weilData_j_eq-and-2-more.md) | theorems | 471–485 | — | — | ⬜ | *not described yet* |
| 27 | [`v_weilData_j_mul_alpha_mul_star`](27-v_weilData_j_mul_alpha_mul_star.md) | lemma | 488–497 | — | — | ⬜ | *not described yet* |
| 28 | [`vacuumRoot`](28-vacuumRoot.md) | def | 500–515 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `vacuumRoot_pow_numInfPlaces`, `exists_chiFin_alpha_pow_mem`, `exists_vacuumRoot_pow_mem`](29-vacuumRoot_pow_numInfPlaces-and-2-more.md) | theorems | 518–540 | — | — | ⬜ | *not described yet* |
| 30 | [`ideleAbs_alpha_eq_prod`](30-ideleAbs_alpha_eq_prod.md) | lemma | 543–560 | — | — | ⬜ | *not described yet* |
| 31 | [`norm_gal_vacuumRoot`](31-norm_gal_vacuumRoot.md) | lemma | 563–596 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/CMSplittingCharacters.lean`](../../../../Lib/ClassField/Global/CMSplittingCharacters.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/AlgebraicValues.lean`](../../../../Lib/ClassField/HeckeCharacter/AlgebraicValues.lean/README.md) · [`src/New/Derivatives/Field/PrimeDecomposition.lean`](../PrimeDecomposition.lean/README.md)

**Used by files:** [`src/New/Derivatives/Vacuum/TightFrames.lean`](../../Vacuum/TightFrames.lean/README.md)
<!-- /frag:index -->
