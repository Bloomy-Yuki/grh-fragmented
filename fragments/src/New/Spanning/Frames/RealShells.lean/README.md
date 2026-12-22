<!-- frag:readme file src/New/Spanning/Frames/RealShells.lean -->
# `src/New/Spanning/Frames/RealShells.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 794 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [RealShells.lean](../../../../../../src/New/Spanning/Frames/RealShells.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`IsCutBessel`](02-IsCutBessel.md) | structure | 69–81 | — | — | ⬜ | *not described yet* |
| 3 | [`positionBall`](03-positionBall.md) | def | 84–86 | — | — | ⬜ | *not described yet* |
| 4 | [`measurableSet_positionBall`](04-measurableSet_positionBall.md) | lemma | 89–91 | — | — | ⬜ | *not described yet* |
| 5 | [`dyadicShell`](05-dyadicShell.md) | def | 94–97 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_mem_dyadicShell`](06-exists_mem_dyadicShell.md) | lemma | 100–109 | — | — | ⬜ | *not described yet* |
| 7 | [`notMem_positionBall_of_mem_dyadicShell`](07-notMem_positionBall_of_mem_dyadicShell.md) | lemma | 112–125 | — | — | ⬜ | *not described yet* |
| 8 | [`formConst`](08-formConst.md) | def | 128–134 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `isCut_complexData`, `mem_ofSize_gauge`, `isHead_gauge_iff`, `norm_leadingMinor_le_of_besselOrbitalIntegral_ne_zero`, `mul_pow_four_le_s`, `volumeExponent_eq`, `max_pow_le_mul_max_one_pow`, `headWeight_succ_of_le`](09-isCut_complexData-and-7-more.md) | theorems | 137–207 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_gauge_isHead`](10-exists_gauge_isHead.md) | lemma | 210–245 | — | — | ⬜ | *not described yet* |
| 11 | [`pairingNormSq_le`](11-pairingNormSq_le.md) | lemma | 248–277 | — | — | ⬜ | *not described yet* |
| 12 | [`formMajorant_eq_zero_of_lt`](12-formMajorant_eq_zero_of_lt.md) | lemma | 280–310 | — | — | ⬜ | *not described yet* |
| 13 | [`floorForm_eq_zero_of_lt`](13-floorForm_eq_zero_of_lt.md) | lemma | 313–328 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_sq_le_realDepth`](14-exists_sq_le_realDepth.md) | lemma | 331–375 | — | — | ⬜ | *not described yet* |
| 15 | [`hasDeepVector_of_notMem`](15-hasDeepVector_of_notMem.md) | lemma | 378–400 | — | — | ⬜ | *not described yet* |
| 16 | [`floorMassLe`](16-floorMassLe.md) | lemma | 403–424 | — | — | ⬜ | *not described yet* |
| 17 | [`one_le_massBound`](17-one_le_massBound.md) | lemma | 427–432 | — | — | ⬜ | *not described yet* |
| 18 | [`two_mul_div_pow_le_of_pow_le`](18-two_mul_div_pow_le_of_pow_le.md) | lemma | 435–451 | — | — | ⬜ | *not described yet* |
| 19 | [`isShell_dyadicShell`](19-isShell_dyadicShell.md) | lemma | 454–501 | — | — | ⬜ | *not described yet* |
| 20 | [`formConst_mul_lintegral_le`](20-formConst_mul_lintegral_le.md) | lemma | 504–572 | — | — | ⬜ | *not described yet* |
| 21 | [`formConst_mul_setLIntegral_compl_positionBall_le`](21-formConst_mul_setLIntegral_compl_positionBall_le.md) | lemma | 575–613 | — | — | ⬜ | *not described yet* |
| 22 | [`lintegral_formMajorant_ne_top`](22-lintegral_formMajorant_ne_top.md) | lemma | 616–635 | — | — | ⬜ | *not described yet* |
| 23 | [`shell_bound_le_dampedPower`](23-shell_bound_le_dampedPower.md) | lemma | 638–683 | — | — | ⬜ | *not described yet* |
| 24 | [`pi_sq_div_sq_pow_le`](24-pi_sq_div_sq_pow_le.md) | lemma | 686–699 | — | — | ⬜ | *not described yet* |
| 25 | [`norm_floorForm_le`](25-norm_floorForm_le.md) | lemma | 702–794 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Bessel/Orthonormality.lean`](../../Bessel/Orthonormality.lean/README.md) · [`src/New/Spanning/Frames/RealPlaceGauge.lean`](../RealPlaceGauge.lean/README.md) · [`src/New/Spanning/Frames/Shells.lean`](../Shells.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/RealBandLimits.lean`](../RealBandLimits.lean/README.md)
<!-- /frag:index -->
