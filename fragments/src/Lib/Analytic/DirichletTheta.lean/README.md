<!-- frag:readme file src/Lib/Analytic/DirichletTheta.lean -->
# `src/Lib/Analytic/DirichletTheta.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 579 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [DirichletTheta.lean](../../../../../src/Lib/Analytic/DirichletTheta.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–27 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `gaussianMonomial`, `gaussianTheta`, `thetaSeries`, `gaussianMellin`](02-gaussianMonomial-and-3-more.md) | definitions | 30–44 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `measurable_gaussianTheta`, `measurable_thetaSeries`](03-measurable_gaussianTheta-and-1-more.md) | theorems | 47–54 | — | — | ⬜ | *not described yet* |
| 4 | [`mellinConvergent_and_differentiableAt`](04-mellinConvergent_and_differentiableAt.md) | lemma | 57–75 | — | — | ⬜ | *not described yet* |
| 5 | [`mellin_differentiableOn_and_bounded`](05-mellin_differentiableOn_and_bounded.md) | lemma | 78–103 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_gaussianMonomial_le`](06-norm_gaussianMonomial_le.md) | lemma | 106–120 | — | — | ⬜ | *not described yet* |
| 7 | [`summable_and_norm_gaussianTheta_le`](07-summable_and_norm_gaussianTheta_le.md) | lemma | 123–148 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `norm_thetaSeries`, `norm_thetaSeries_le`](08-norm_thetaSeries-and-1-more.md) | theorems | 151–164 | — | — | ⬜ | *not described yet* |
| 9 | [`integrableOn_norm_thetaSeries_div`](09-integrableOn_norm_thetaSeries_div.md) | lemma | 167–179 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `cpow_smul_thetaSeries`, `mellin_thetaSeries_sub_half`, `mellin_pow_mul_comp_sq`](10-cpow_smul_thetaSeries-and-2-more.md) | theorems | 182–205 | — | — | ⬜ | *not described yet* |
| 11 | [`gaussianMellin_eq`](11-gaussianMellin_eq.md) | lemma | 208–218 | — | — | ⬜ | *not described yet* |
| 12 | [`mellin_gaussianTheta`](12-mellin_gaussianTheta.md) | lemma | 221–253 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `mellin_thetaSeries`, `norm_mul_moebius_le_one`](13-mellin_thetaSeries-and-1-more.md) | theorems | 256–267 | — | — | ⬜ | *not described yet* |
| 14 | [`mellin_thetaSeries_moebius`](14-mellin_thetaSeries_moebius.md) | lemma | 270–280 | — | — | ⬜ | *not described yet* |
| 15 | [`two_mul_gaussianTheta`](15-two_mul_gaussianTheta.md) | lemma | 283–294 | — | — | ⬜ | *not described yet* |
| 16 | [`poisson_summation_gaussianMonomial`](16-poisson_summation_gaussianMonomial.md) | lemma | 297–322 | — | — | ⬜ | *not described yet* |
| 17 | [`gaussianMellin_differentiableOn_and_bdd`](17-gaussianMellin_differentiableOn_and_bdd.md) | lemma | 325–333 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_pos_le_norm_gaussianMellin`](18-exists_pos_le_norm_gaussianMellin.md) | lemma | 336–344 | — | — | ⬜ | *not described yet* |
| 19 | [`hasSum_mul_gaussianMonomial_of_classes`](19-hasSum_mul_gaussianMonomial_of_classes.md) | lemma | 347–368 | — | — | ⬜ | *not described yet* |
| 20 | [`hasSum_invDFT_mul_gaussianMonomial`](20-hasSum_invDFT_mul_gaussianMonomial.md) | lemma | 371–394 | — | — | ⬜ | *not described yet* |
| 21 | [`gaussianTheta_poisson_summation`](21-gaussianTheta_poisson_summation.md) | lemma | 397–434 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_thetaSeries_inv`](22-norm_thetaSeries_inv.md) | theorem | 437–458 | — | — | ⬜ | *not described yet* |
| 23 | [`norm_gaussianTheta_char_le`](23-norm_gaussianTheta_char_le.md) | lemma | 461–485 | — | — | ⬜ | *not described yet* |
| 24 | [`mellin_gaussianTheta_char`](24-mellin_gaussianTheta_char.md) | lemma | 488–507 | — | — | ⬜ | *not described yet* |
| 25 | [`hasMellin_thetaSeries_char`](25-hasMellin_thetaSeries_char.md) | theorem | 510–522 | — | — | ⬜ | *not described yet* |
| 26 | [`image_inv_const_mul_Ioo`](26-image_inv_const_mul_Ioo.md) | lemma | 525–536 | — | — | ⬜ | *not described yet* |
| 27 | [`integral_norm_thetaSeries_div`](27-integral_norm_thetaSeries_div.md) | lemma | 539–579 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Analytic/PolyaVinogradov.lean`](../PolyaVinogradov.lean/README.md)

**Used by files:** [`src/Lib/Analytic/QuadraticTwist.lean`](../QuadraticTwist.lean/README.md)
<!-- /frag:index -->
