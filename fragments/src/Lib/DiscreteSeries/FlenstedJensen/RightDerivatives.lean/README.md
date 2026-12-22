<!-- frag:readme file src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean -->
# `src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 550 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [RightDerivatives.lean](../../../../../../src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`smoothMatrixFunctions`](02-smoothMatrixFunctions.md) | def | 62–68 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `smoothMatrixFunctions.differentiable_coe`, `expU_zero`, `U.continuous_mat`, `continuous_expU`, `hasDerivAt_expU`](03-smoothMatrixFunctions.differentiable_coe-and-4-more.md) | theorems | 71–104 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `smoothMatrixFunctions.restrictU`, `SmoothU`](04-smoothMatrixFunctions.restrictU-and-1-more.md) | definitions | 107–122 | — | — | ⬜ | *not described yet* |
| 5 | [`GlModule.onRange`](05-GlModule.onRange.md) | def | 125–149 | — | — | ⬜ | *not described yet* |
| 6 | [`GlModule.onRange_apply`](06-GlModule.onRange_apply.md) | theorem | 152–158 | — | — | ⬜ | *not described yet* |
| 7 | [`GlModule.exists_action_on_range`](07-GlModule.exists_action_on_range.md) | theorem | 161–171 | — | — | ⬜ | *not described yet* |
| 8 | [`unitaryLiePart`](08-unitaryLiePart.md) | def | 174–181 | — | — | ⬜ | *not described yet* |
| 9 | [`eq_unitaryLiePart_add_I_smul`](09-eq_unitaryLiePart_add_I_smul.md) | theorem | 184–193 | — | — | ⬜ | *not described yet* |
| 10 | [`smoothMatrixFunctions.mulRightDeriv`](10-smoothMatrixFunctions.mulRightDeriv.md) | def | 196–208 | — | — | ⬜ | *not described yet* |
| 11 | [`rightDerivMatrix`](11-rightDerivMatrix.md) | def | 211–243 | — | — | ⬜ | *not described yet* |
| 12 | [`rightDerivMatrix_apply_apply`](12-rightDerivMatrix_apply_apply.md) | theorem | 246–254 | — | — | ⬜ | *not described yet* |
| 13 | [`restrictU_rightDerivMatrix_eq_zero`](13-restrictU_rightDerivMatrix_eq_zero.md) | theorem | 257–272 | — | — | ⬜ | *not described yet* |
| 14 | [`rightDeriv`](14-rightDeriv.md) | def | 275–279 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `rightDeriv_restrictU`, `SmoothU.continuous`](15-rightDeriv_restrictU-and-1-more.md) | theorems | 282–299 | — | — | ⬜ | *not described yet* |
| 16 | [`hasDerivAt_curve`](16-hasDerivAt_curve.md) | theorem | 302–320 | — | — | ⬜ | *not described yet* |
| 17 | [`hasDerivAt_rightDeriv_expU`](17-hasDerivAt_rightDeriv_expU.md) | theorem | 323–330 | — | — | ⬜ | *not described yet* |
| 18 | [`rightDeriv_apply_eq_of_hasFDerivAt`](18-rightDeriv_apply_eq_of_hasFDerivAt.md) | theorem | 333–349 | — | — | ⬜ | *not described yet* |
| 19 | [`rightDeriv_comp_clm`](19-rightDeriv_comp_clm.md) | theorem | 352–378 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `Bumps`, `bumpDeriv`](20-Bumps-and-1-more.md) | definitions | 381–409 | — | — | ⬜ | *not described yet* |
| 21 | [`norm_bump_smul_sub_le_indicator`](21-norm_bump_smul_sub_le_indicator.md) | theorem | 412–444 | — | — | ⬜ | *not described yet* |
| 22 | [`integrable_bump_inv_smul`](22-integrable_bump_inv_smul.md) | theorem | 447–452 | — | — | ⬜ | *not described yet* |
| 23 | [`smear`](23-smear.md) | def | 455–463 | — | — | ⬜ | *not described yet* |
| 24 | [`smear_apply_eq_integral_inv_mul`](24-smear_apply_eq_integral_inv_mul.md) | theorem | 466–472 | — | — | ⬜ | *not described yet* |
| 25 | [`hasDerivAt_smear`](25-hasDerivAt_smear.md) | theorem | 475–524 | — | — | ⬜ | *not described yet* |
| 26 | [`rightDeriv_smear`](26-rightDeriv_smear.md) | theorem | 527–550 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Haar/TotalMass.lean`](../../Haar/TotalMass.lean/README.md) · [`src/Lib/DiscreteSeries/Rigidity/RepresentationsAndCasimirs.lean`](../../Rigidity/RepresentationsAndCasimirs.lean/README.md) · [`src/Lib/General/Analysis/HolomorphicIntegrals.lean`](../../../General/Analysis/HolomorphicIntegrals.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Bessel/UnipotentHaarMeasure.lean`](../../Bessel/UnipotentHaarMeasure.lean/README.md) · [`src/Lib/DiscreteSeries/Holomorphic/MaximalCompactMinors.lean`](../../Holomorphic/MaximalCompactMinors.lean/README.md) · [`src/Lib/Weil/Fock/OscillatorPair.lean`](../../../Weil/Fock/OscillatorPair.lean/README.md)
<!-- /frag:index -->
