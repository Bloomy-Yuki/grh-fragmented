<!-- frag:readme file src/New/Derivatives/Vacuum/IntegralVacuum.lean -->
# `src/New/Derivatives/Vacuum/IntegralVacuum.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 708 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [IntegralVacuum.lean](../../../../../../src/New/Derivatives/Vacuum/IntegralVacuum.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_norm_gal_torsion_value_le`](02-exists_norm_gal_torsion_value_le.md) | lemma | 59–78 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_smul_vac_eq_sum`](03-exists_smul_vac_eq_sum.md) | lemma | 81–106 | — | — | ⬜ | *not described yet* |
| 4 | [`zetaCoord`](04-zetaCoord.md) | def | 109–112 | — | — | ⬜ | *not described yet* |
| 5 | [`zetaCoord_smul`](05-zetaCoord_smul.md) | lemma | 115–118 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `zetaCoordThetaTranslate`, `zetaLinearSeries`](06-zetaCoordThetaTranslate-and-1-more.md) | definitions | 121–138 | — | — | ⬜ | *not described yet* |
| 7 | [`IsThetaProduct`](07-IsThetaProduct.md) | structure | 141–167 | — | — | ⬜ | *not described yet* |
| 8 | [`IsThetaProduct.theta_eq_one`](08-IsThetaProduct.theta_eq_one.md) | lemma | 170–173 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_isThetaProduct`](09-exists_isThetaProduct.md) | lemma | 176–200 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_isThetaProduct_cmCurve`](10-exists_isThetaProduct_cmCurve.md) | lemma | 203–208 | — | — | ⬜ | *not described yet* |
| 11 | [`IsThetaProduct.exists_smul_vacElem_eq_sum`](11-IsThetaProduct.exists_smul_vacElem_eq_sum.md) | lemma | 211–226 | — | — | ⬜ | *not described yet* |
| 12 | [`sq_q₁_pow_card_infinitePlace_le`](12-sq_q1_pow_card_infinitePlace_le.md) | lemma | 229–241 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_mul_vacElem_integral_bounded`](13-exists_mul_vacElem_integral_bounded.md) | lemma | 244–296 | — | — | ⬜ | *not described yet* |
| 14 | [`vacuumBoundConst`](14-vacuumBoundConst.md) | def | 299–303 | — | — | ⬜ | *not described yet* |
| 15 | [`IsVacuumScale`](15-IsVacuumScale.md) | structure | 306–329 | — | — | ⬜ | *not described yet* |
| 16 | [`vacuumScale`](16-vacuumScale.md) | def | 332–335 | — | — | ⬜ | *not described yet* |
| 17 | [`isVacuumScale_vacuumScale`](17-isVacuumScale_vacuumScale.md) | theorem | 338–341 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `intVacuum`, `integralAfter`, `standardData`](18-intVacuum-and-2-more.md) | definitions | 344–368 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `vacuumScale_ne_zero`, `intVacuum_finVec_eq_prod`, `norm_intVacuum_le_one`, `norm_gal_intVacuum_le`](19-vacuumScale_ne_zero-and-3-more.md) | theorems | 371–412 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_algEquiv_norm_eq`](20-exists_algEquiv_norm_eq.md) | lemma | 415–427 | — | — | ⬜ | *not described yet* |
| 21 | [`norm_ringEquiv_intVacuum_le`](21-norm_ringEquiv_intVacuum_le.md) | lemma | 430–437 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_dataInner_self_le`](22-norm_dataInner_self_le.md) | lemma | 440–460 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_intVacuum_ne_zero`](23-exists_intVacuum_ne_zero.md) | lemma | 463–473 | — | — | ⬜ | *not described yet* |
| 24 | [`bigOmega_pos`](24-bigOmega_pos.md) | lemma | 476–490 | — | — | ⬜ | *not described yet* |
| 25 | [`jetScale_ne_zero`](25-jetScale_ne_zero.md) | lemma | 493–503 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_gal_periodFactor_div_mul_areaScale_sq`](26-norm_gal_periodFactor_div_mul_areaScale_sq.md) | lemma | 506–527 | — | — | ⬜ | *not described yet* |
| 27 | [`finitePart_le_span_translates`](27-finitePart_le_span_translates.md) | lemma | 530–549 | — | — | ⬜ | *not described yet* |
| 28 | [`map_zetaLinearSeries`](28-map_zetaLinearSeries.md) | lemma | 552–576 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_rational_translate_eq`](29-exists_rational_translate_eq.md) | lemma | 579–602 | — | — | ⬜ | *not described yet* |
| 30 | [`IsThetaProduct.isJetConjugate_of_map_taylorAtZero_eq`](30-IsThetaProduct.isJetConjugate_of_map_taylorAtZero_eq.md) | lemma | 605–635 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_isJetConjugate_translates`](31-exists_isJetConjugate_translates.md) | lemma | 638–708 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/FiniteLattices.lean`](../../../../Lib/CM/FiniteLattices.lean/README.md) · [`src/Lib/Weil/Construction/CanonicalTheta.lean`](../../../../Lib/Weil/Construction/CanonicalTheta.lean/README.md) · [`src/New/Derivatives/Vacuum/TightFrames.lean`](../TightFrames.lean/README.md)

**Used by files:** [`src/New/Derivatives/Vacuum/JetIntegrality.lean`](../JetIntegrality.lean/README.md) · [`src/New/Derivatives/Vacuum/Scale.lean`](../Scale.lean/README.md) · [`src/New/Reduction/Data/AdmissibleData.lean`](../../../Reduction/Data/AdmissibleData.lean/README.md)
<!-- /frag:index -->
