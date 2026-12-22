<!-- frag:readme file src/Lib/Weil/MixedModel/ZeroTerm.lean -->
# `src/Lib/Weil/MixedModel/ZeroTerm.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 872 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [ZeroTerm.lean](../../../../../../src/Lib/Weil/MixedModel/ZeroTerm.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`isContPeriodic_along_k`](02-isContPeriodic_along_k.md) | lemma | 69–81 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_zeroTerm`](03-exists_zeroTerm.md) | lemma | 84–140 | — | — | ⬜ | *not described yet* |
| 4 | [`zeroTerm`](04-zeroTerm.md) | def | 143–145 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `zeroTerm_apply`, `zeroTerm_rho_kAdelic`, `zeroTerm_rho_iAdelic`](05-zeroTerm_apply-and-2-more.md) | theorems | 148–167 | — | — | ⬜ | *not described yet* |
| 6 | [`slice`](06-slice.md) | def | 170–172 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `slice_zero`, `isMixedLaw_slice`, `ratMap_mul_toAdele`, `ratMap_mul_ratMap`, `map_mulVec_mem_ratVectors`, `comp_kAdelic`](07-slice_zero-and-5-more.md) | theorems | 175–232 | — | — | ⬜ | *not described yet* |
| 8 | [`zeroTerm_comp`](08-zeroTerm_comp.md) | lemma | 235–257 | — | — | ⬜ | *not described yet* |
| 9 | [`kAdelic_mul_kCoord_mul_kAdelic`](09-kAdelic_mul_kCoord_mul_kAdelic.md) | lemma | 260–268 | — | — | ⬜ | *not described yet* |
| 10 | [`zeroTerm_congr`](10-zeroTerm_congr.md) | lemma | 271–307 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `finFrameVector`, `sliceDatum`](11-finFrameVector-and-1-more.md) | definitions | 310–351 | — | — | ⬜ | *not described yet* |
| 12 | [`smul_finFrameVector`](12-smul_finFrameVector.md) | lemma | 354–360 | — | — | ⬜ | *not described yet* |
| 13 | [`adjoint_mulVec_finFrameVector`](13-adjoint_mulVec_finFrameVector.md) | lemma | 363–377 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_eq_finFrameVector`](14-exists_eq_finFrameVector.md) | lemma | 380–396 | — | — | ⬜ | *not described yet* |
| 15 | [`star_dot_finFrameVector`](15-star_dot_finFrameVector.md) | lemma | 399–406 | — | — | ⬜ | *not described yet* |
| 16 | [`IsAdapted.finFrameVector_mem_integralBox`](16-IsAdapted.finFrameVector_mem_integralBox.md) | lemma | 409–426 | — | — | ⬜ | *not described yet* |
| 17 | [`IsMixedLaw.apply_omega_rho_finFrameVector`](17-IsMixedLaw.apply_omega_rho_finFrameVector.md) | lemma | 429–468 | — | — | ⬜ | *not described yet* |
| 18 | [`IsAdapted.omega_projOn_of_isMixedLaw`](18-IsAdapted.omega_projOn_of_isMixedLaw.md) | lemma | 471–521 | — | — | ⬜ | *not described yet* |
| 19 | [`IsAdapted.omega_projOn_adelic_of_isMixedLaw`](19-IsAdapted.omega_projOn_adelic_of_isMixedLaw.md) | lemma | 524–568 | — | — | ⬜ | *not described yet* |
| 20 | [`IsAdapted.exists_omega_vacElem_of_isMixedLaw`](20-IsAdapted.exists_omega_vacElem_of_isMixedLaw.md) | lemma | 571–624 | — | — | ⬜ | *not described yet* |
| 21 | [`IsAdapted.omega_schrodingerOp_of_isMixedLaw`](21-IsAdapted.omega_schrodingerOp_of_isMixedLaw.md) | lemma | 627–705 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_tsum_slice_le`](22-exists_tsum_slice_le.md) | lemma | 708–749 | — | — | ⬜ | *not described yet* |
| 23 | [`tsum_enorm_slice_le`](23-tsum_enorm_slice_le.md) | lemma | 752–759 | — | — | ⬜ | *not described yet* |
| 24 | [`summable_norm_slice`](24-summable_norm_slice.md) | lemma | 762–764 | — | — | ⬜ | *not described yet* |
| 25 | [`hasSum_theta_slice`](25-hasSum_theta_slice.md) | lemma | 767–795 | — | — | ⬜ | *not described yet* |
| 26 | [`zeroTerm_ne_zero`](26-zeroTerm_ne_zero.md) | lemma | 798–810 | — | — | ⬜ | *not described yet* |
| 27 | [`IsAdapted.slice_omega_vacElem`](27-IsAdapted.slice_omega_vacElem.md) | lemma | 813–830 | — | — | ⬜ | *not described yet* |
| 28 | [`IsAdapted.slice_omega_eq_integral`](28-IsAdapted.slice_omega_eq_integral.md) | lemma | 833–872 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Holomorphic/MaximalCompactMinors.lean`](../../../DiscreteSeries/Holomorphic/MaximalCompactMinors.lean/README.md) · [`src/Lib/Weil/MixedModel/NamedData.lean`](../NamedData.lean/README.md) · [`src/Lib/Weil/MixedModel/RealTheta.lean`](../RealTheta.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/SingularForms/CentreCoefficients.lean`](../../../SiegelWeil/SingularForms/CentreCoefficients.lean/README.md) · [`src/Lib/Weil/MixedModel/ThetaInvariance.lean`](../ThetaInvariance.lean/README.md)
<!-- /frag:index -->
