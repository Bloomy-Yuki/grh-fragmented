<!-- frag:readme file src/New/Spanning/Frames/FixedLines.lean -->
# `src/New/Spanning/Frames/FixedLines.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 953 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [FixedLines.lean](../../../../../../src/New/Spanning/Frames/FixedLines.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`chosenPlacesAndConj`](02-chosenPlacesAndConj.md) | def | 60–66 | — | — | ⬜ | *not described yet* |
| 3 | [`mem_chosenPlacesAndConj`](03-mem_chosenPlacesAndConj.md) | theorem | 69–72 | — | — | ⬜ | *not described yet* |
| 4 | [`b_pow_ten_le_q`](04-b_pow_ten_le_q.md) | theorem | 75–91 | — | — | ⬜ | *not described yet* |
| 5 | [`card_le_b_of_subset_chosenPlacesAndConj`](05-card_le_b_of_subset_chosenPlacesAndConj.md) | theorem | 94–107 | — | — | ⬜ | *not described yet* |
| 6 | [`volume_integers_diff_intUnits_le`](06-volume_integers_diff_intUnits_le.md) | theorem | 110–174 | — | — | ⬜ | *not described yet* |
| 7 | [`add_inv_pow_mul_mul_pow_le`](07-add_inv_pow_mul_mul_pow_le.md) | theorem | 177–187 | — | — | ⬜ | *not described yet* |
| 8 | [`range_toPlaces_latticeStabilizer`](08-range_toPlaces_latticeStabilizer.md) | theorem | 190–212 | — | — | ⬜ | *not described yet* |
| 9 | [`v_ideleM_lt_one`](09-v_ideleM_lt_one.md) | theorem | 215–225 | — | — | ⬜ | *not described yet* |
| 10 | [`reduceAt_eq_zero_of_inv_ideleM_smul`](10-reduceAt_eq_zero_of_inv_ideleM_smul.md) | theorem | 228–237 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_of_inv_ideleM_mem_integralOff`](11-mem_of_inv_ideleM_mem_integralOff.md) | theorem | 240–250 | — | — | ⬜ | *not described yet* |
| 12 | [`IsFillingData.reduction_eq_one`](12-IsFillingData.reduction_eq_one.md) | theorem | 253–278 | — | — | ⬜ | *not described yet* |
| 13 | [`index_comap_vectorFixer`](13-index_comap_vectorFixer.md) | theorem | 281–302 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_exponent_le_k`](14-exists_exponent_le_k.md) | theorem | 305–316 | — | — | ⬜ | *not described yet* |
| 15 | [`IsFillingData.massIntegral_mul_le_of_relIndex_eq`](15-IsFillingData.massIntegral_mul_le_of_relIndex_eq.md) | theorem | 319–395 | — | — | ⬜ | *not described yet* |
| 16 | [`IsFillingData.exists_intermediateGroup_one_place`](16-IsFillingData.exists_intermediateGroup_one_place.md) | theorem | 398–463 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `placeFiber`, `evalFiber`](17-placeFiber-and-1-more.md) | definitions | 466–483 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `evalFiber_apply`, `forall_placeFiber`, `eq_iff_evalFiber_eq`, `mem_O_iff_evalFiber_mem`](18-evalFiber_apply-and-3-more.md) | theorems | 486–517 | — | — | ⬜ | *not described yet* |
| 19 | [`charOnPlaces_eq_prod_fibers`](19-charOnPlaces_eq_prod_fibers.md) | theorem | 520–538 | — | — | ⬜ | *not described yet* |
| 20 | [`toFibers`](20-toFibers.md) | def | 541–553 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `toFibers_apply`, `toFibers_toPlaces`](21-toFibers_apply-and-1-more.md) | theorems | 556–570 | — | — | ⬜ | *not described yet* |
| 22 | [`toFibers_surjective`](22-toFibers_surjective.md) | lemma | 573–595 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_unitaryLevel_iff_toFibers`](23-mem_unitaryLevel_iff_toFibers.md) | lemma | 598–627 | — | — | ⬜ | *not described yet* |
| 24 | [`unitaryLevel_eq_comap_toFibers`](24-unitaryLevel_eq_comap_toFibers.md) | lemma | 630–639 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_besselU_iff_toFibers`](25-mem_besselU_iff_toFibers.md) | lemma | 642–657 | — | — | ⬜ | *not described yet* |
| 26 | [`measurableEmbedding_toFibers`](26-measurableEmbedding_toFibers.md) | lemma | 660–679 | — | — | ⬜ | *not described yet* |
| 27 | [`extendedBesselChar_eq_prod_toFibers`](27-extendedBesselChar_eq_prod_toFibers.md) | lemma | 682–722 | — | — | ⬜ | *not described yet* |
| 28 | [`IsFillingData.levelUnit_eq_map_evalFiber`](28-IsFillingData.levelUnit_eq_map_evalFiber.md) | lemma | 725–736 | — | — | ⬜ | *not described yet* |
| 29 | [`IsFillingData.exists_massIntegral_pi_eq`](29-IsFillingData.exists_massIntegral_pi_eq.md) | lemma | 739–801 | — | — | ⬜ | *not described yet* |
| 30 | [`IsFillingData.massIntegral_pi_mul_le`](30-IsFillingData.massIntegral_pi_mul_le.md) | lemma | 804–840 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_option_eq_some_iff`](31-exists_option_eq_some_iff.md) | theorem | 843–869 | — | — | ⬜ | *not described yet* |
| 32 | [`IsFillingData.exists_intermediateGroup_places`](32-IsFillingData.exists_intermediateGroup_places.md) | theorem | 872–953 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../../../Lib/General/LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/Lib/General/LinearAlgebra/TensorChains.lean`](../../../../Lib/General/LinearAlgebra/TensorChains.lean/README.md) · [`src/New/Spanning/Frames/FiniteShells.lean`](../FiniteShells.lean/README.md) · [`src/New/Spanning/MainTerm/FillingLevel.lean`](../../MainTerm/FillingLevel.lean/README.md) · [`src/New/Spanning/Unfolding/Climbing.lean`](../../Unfolding/Climbing.lean/README.md)

**Used by files:** [`src/New/Spanning/MainTerm/FiniteSieveSystem.lean`](../../MainTerm/FiniteSieveSystem.lean/README.md)
<!-- /frag:index -->
