<!-- frag:readme file src/New/Spanning/Frames/TopCorrelation.lean -->
# `src/New/Spanning/Frames/TopCorrelation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 813 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [TopCorrelation.lean](../../../../../../src/New/Spanning/Frames/TopCorrelation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `sum_sum_mul_integral`, `sum_sum_mul_integral_nonneg`](02-sum_sum_mul_integral-and-1-more.md) | theorems | 53–67 | — | — | ⬜ | *not described yet* |
| 3 | [`lintegral_ofReal_re_sum_sum_mul`](03-lintegral_ofReal_re_sum_sum_mul.md) | lemma | 70–87 | — | — | ⬜ | *not described yet* |
| 4 | [`eventually_forall_apply_add_smul_eq`](04-eventually_forall_apply_add_smul_eq.md) | lemma | 90–108 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_unit_forall_apply_eq_of_inv_smul_sub_mem`](05-exists_unit_forall_apply_eq_of_inv_smul_sub_mem.md) | lemma | 111–129 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_step_function_extension`](06-exists_step_function_extension.md) | theorem | 132–210 | — | — | ⬜ | *not described yet* |
| 7 | [`besselOrbitalIntegral_apply`](07-besselOrbitalIntegral_apply.md) | lemma | 213–217 | — | — | ⬜ | *not described yet* |
| 8 | [`besselOrbitalIntegral_congr`](08-besselOrbitalIntegral_congr.md) | lemma | 220–231 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_ne_zero_of_besselOrbitalIntegral_ne_zero`](09-exists_ne_zero_of_besselOrbitalIntegral_ne_zero.md) | lemma | 234–246 | — | — | ⬜ | *not described yet* |
| 10 | [`IntegralPlace.modulus_eq_of_inv_mul_mem_units`](10-IntegralPlace.modulus_eq_of_inv_mul_mem_units.md) | lemma | 249–264 | — | — | ⬜ | *not described yet* |
| 11 | [`PlaceData.scaledOrbitalIntegral`](11-PlaceData.scaledOrbitalIntegral.md) | def | 267–280 | — | — | ⬜ | *not described yet* |
| 12 | [`PlaceData.besselVector_apply`](12-PlaceData.besselVector_apply.md) | lemma | 283–287 | — | — | ⬜ | *not described yet* |
| 13 | [`PlaceData.besselVector_mul_left`](13-PlaceData.besselVector_mul_left.md) | lemma | 290–310 | — | — | ⬜ | *not described yet* |
| 14 | [`PlaceData.besselVector_mul_right`](14-PlaceData.besselVector_mul_right.md) | lemma | 313–328 | — | — | ⬜ | *not described yet* |
| 15 | [`PlaceData.continuous_besselVector`](15-PlaceData.continuous_besselVector.md) | lemma | 331–333 | — | — | ⬜ | *not described yet* |
| 16 | [`PlaceData.unfoldedPairing`](16-PlaceData.unfoldedPairing.md) | def | 336–342 | — | — | ⬜ | *not described yet* |
| 17 | [`PlaceData.continuous_unfoldedPairing`](17-PlaceData.continuous_unfoldedPairing.md) | lemma | 345–349 | — | — | ⬜ | *not described yet* |
| 18 | [`frameGram_top_eq_of_mem_besselH`](18-frameGram_top_eq_of_mem_besselH.md) | lemma | 352–366 | — | — | ⬜ | *not described yet* |
| 19 | [`inv_weylElem_mul_inv_mul`](19-inv_weylElem_mul_inv_mul.md) | lemma | 369–379 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_gauge_isHead`](20-exists_gauge_isHead.md) | lemma | 382–415 | — | — | ⬜ | *not described yet* |
| 21 | [`eventually_scaledOrbitalIntegral_mul_eq_self`](21-eventually_scaledOrbitalIntegral_mul_eq_self.md) | lemma | 418–470 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_isCompact_scaledOrbitalIntegral_support`](22-exists_isCompact_scaledOrbitalIntegral_support.md) | lemma | 473–498 | — | — | ⬜ | *not described yet* |
| 23 | [`inner_scaledOrbitalIntegral`](23-inner_scaledOrbitalIntegral.md) | lemma | 501–523 | — | — | ⬜ | *not described yet* |
| 24 | [`hasMatrixSize_of_unfoldedPairing_ne_zero`](24-hasMatrixSize_of_unfoldedPairing_ne_zero.md) | lemma | 526–546 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_lintegral_enorm_unfoldedPairing_le`](25-exists_lintegral_enorm_unfoldedPairing_le.md) | lemma | 549–573 | — | — | ⬜ | *not described yet* |
| 26 | [`integrable_unfoldedPairing`](26-integrable_unfoldedPairing.md) | lemma | 576–617 | — | — | ⬜ | *not described yet* |
| 27 | [`integrable_inner_scaledOrbitalIntegral`](27-integrable_inner_scaledOrbitalIntegral.md) | lemma | 620–636 | — | — | ⬜ | *not described yet* |
| 28 | [`_root_.New.Floors.PlaceData.unfoldedPairing_mul_inv`](28-_root_.New.Floors.PlaceData.unfoldedPairing_mul_inv.md) | lemma | 639–657 | — | — | ⬜ | *not described yet* |
| 29 | [`identDistrib_unfoldedPairing`](29-identDistrib_unfoldedPairing.md) | lemma | 660–727 | — | — | ⬜ | *not described yet* |
| 30 | [`_root_.New.Floors.integral_prod_prod_prod_prod_symm`](30-_root_.New.Floors.integral_prod_prod_prod_prod_symm.md) | lemma | 730–741 | — | — | ⬜ | *not described yet* |
| 31 | [`floorForm_top_eq_integral`](31-floorForm_top_eq_integral.md) | lemma | 744–813 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Frames/BesselVector.lean`](../BesselVector.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/TopFloor.lean`](../TopFloor.lean/README.md) · [`src/New/Spanning/MainTerm/GlobalToLocal.lean`](../../MainTerm/GlobalToLocal.lean/README.md)
<!-- /frag:index -->
