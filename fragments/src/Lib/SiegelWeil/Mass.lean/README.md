<!-- frag:readme file src/Lib/SiegelWeil/Mass.lean -->
# `src/Lib/SiegelWeil/Mass.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 493 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [Mass.lean](../../../../../src/Lib/SiegelWeil/Mass.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`mem_stdRatPoints_iff`](02-mem_stdRatPoints_iff.md) | lemma | 60–73 | — | — | ⬜ | *not described yet* |
| 3 | [`classSum_stdRatPoints_eq_mass`](03-classSum_stdRatPoints_eq_mass.md) | lemma | 76–103 | — | — | ⬜ | *not described yet* |
| 4 | [`mass_pos`](04-mass_pos.md) | lemma | 106–109 | — | — | ⬜ | *not described yet* |
| 5 | [`normOneLatticeVectors`](05-normOneLatticeVectors.md) | def | 112–116 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `replicateCol_gram_eq_one`, `exists_mulVec_eq_of_star_dotProduct_eq_one`, `exists_mem_stdLevel_mulVec_eq_of_norm_one`](06-replicateCol_gram_eq_one-and-2-more.md) | theorems | 119–143 | — | — | ⬜ | *not described yet* |
| 7 | [`image_normOneLatticeVectors_eq_orbit_inter`](07-image_normOneLatticeVectors_eq_orbit_inter.md) | lemma | 146–185 | — | — | ⬜ | *not described yet* |
| 8 | [`classSum_card_norm_one_eq_mass`](08-classSum_card_norm_one_eq_mass.md) | lemma | 188–229 | — | — | ⬜ | *not described yet* |
| 9 | [`idealZeta`](09-idealZeta.md) | def | 232–248 | — | — | ⬜ | *not described yet* |
| 10 | [`le_two_of_pow_le_ofReal`](10-le_two_of_pow_le_ofReal.md) | lemma | 251–256 | — | — | ⬜ | *not described yet* |
| 11 | [`lintegral_le_idealZeta_mul`](11-lintegral_le_idealZeta_mul.md) | lemma | 259–284 | — | — | ⬜ | *not described yet* |
| 12 | [`coe_stdLattice`](12-coe_stdLattice.md) | lemma | 287–289 | — | — | ⬜ | *not described yet* |
| 13 | [`characterKernel`](13-characterKernel.md) | def | 292–302 | — | — | ⬜ | *not described yet* |
| 14 | [`isOpen_characterKernel`](14-isOpen_characterKernel.md) | lemma | 305–310 | — | — | ⬜ | *not described yet* |
| 15 | [`conductorIdeal`](15-conductorIdeal.md) | def | 313–317 | — | — | ⬜ | *not described yet* |
| 16 | [`cardQuot_conductorIdeal_ne_zero`](16-cardQuot_conductorIdeal_ne_zero.md) | lemma | 320–323 | — | — | ⬜ | *not described yet* |
| 17 | [`gauss_sum_sq_le`](17-gauss_sum_sq_le.md) | lemma | 326–384 | — | — | ⬜ | *not described yet* |
| 18 | [`lintegral_gauss_sum_le_idealZeta`](18-lintegral_gauss_sum_le_idealZeta.md) | lemma | 387–444 | — | — | ⬜ | *not described yet* |
| 19 | [`idealZeta_intAdeles_pow_le`](19-idealZeta_intAdeles_pow_le.md) | lemma | 447–493 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Reduction/DefiniteClassSums.lean`](../../Adelic/Reduction/DefiniteClassSums.lean/README.md) · [`src/Lib/ClassField/HeckeL/EulerProduct.lean`](../../ClassField/HeckeL/EulerProduct.lean/README.md) · [`src/Lib/Weil/Construction/FiniteMultiplier.lean`](../../Weil/Construction/FiniteMultiplier.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Adeles/SemilocalProducts.lean`](../../Adelic/Adeles/SemilocalProducts.lean/README.md) · [`src/Lib/SiegelWeil/OneVector/FinitePlaceDensity.lean`](../OneVector/FinitePlaceDensity.lean/README.md) · [`src/New/Spanning/RemainingTerms/Discriminants.lean`](../../../New/Spanning/RemainingTerms/Discriminants.lean/README.md)
<!-- /frag:index -->
