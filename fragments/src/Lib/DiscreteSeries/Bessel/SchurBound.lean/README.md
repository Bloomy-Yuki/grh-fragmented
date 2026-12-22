<!-- frag:readme file src/Lib/DiscreteSeries/Bessel/SchurBound.lean -->
# `src/Lib/DiscreteSeries/Bessel/SchurBound.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 721 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [SchurBound.lean](../../../../../../src/Lib/DiscreteSeries/Bessel/SchurBound.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`besselCharMatrix`](02-besselCharMatrix.md) | def | 53–61 | — | — | ⬜ | *not described yet* |
| 3 | [`trace_besselCharMatrix_mul`](03-trace_besselCharMatrix_mul.md) | lemma | 64–87 | — | — | ⬜ | *not described yet* |
| 4 | [`simpleRootSum_inv`](04-simpleRootSum_inv.md) | lemma | 90–97 | — | — | ⬜ | *not described yet* |
| 5 | [`lintegral_enorm_sq`](05-lintegral_enorm_sq.md) | lemma | 100–128 | — | — | ⬜ | *not described yet* |
| 6 | [`IsIdempotentKernel.integral_inv_mul_translate`](06-IsIdempotentKernel.integral_inv_mul_translate.md) | theorem | 131–138 | — | — | ⬜ | *not described yet* |
| 7 | [`convolve_star`](07-convolve_star.md) | theorem | 141–152 | — | — | ⬜ | *not described yet* |
| 8 | [`integrable_convolve`](08-integrable_convolve.md) | theorem | 155–160 | — | — | ⬜ | *not described yet* |
| 9 | [`IsBoundedMeasurable.continuous_convolve`](09-IsBoundedMeasurable.continuous_convolve.md) | theorem | 163–182 | — | — | ⬜ | *not described yet* |
| 10 | [`IsBoundedMeasurable.convolve_right`](10-IsBoundedMeasurable.convolve_right.md) | theorem | 185–192 | — | — | ⬜ | *not described yet* |
| 11 | [`IsBoundedMeasurable.integrable_smul`](11-IsBoundedMeasurable.integrable_smul.md) | theorem | 195–201 | — | — | ⬜ | *not described yet* |
| 12 | [`IsBoundedMeasurable.convolve_assoc`](12-IsBoundedMeasurable.convolve_assoc.md) | theorem | 204–215 | — | — | ⬜ | *not described yet* |
| 13 | [`IsBoundedMeasurable.identDistrib_norm_translate`](13-IsBoundedMeasurable.identDistrib_norm_translate.md) | theorem | 218–231 | — | — | ⬜ | *not described yet* |
| 14 | [`IsBoundedMeasurable.integrable_prod_translate`](14-IsBoundedMeasurable.integrable_prod_translate.md) | theorem | 234–254 | — | — | ⬜ | *not described yet* |
| 15 | [`IsBoundedMeasurable.integral_inner_convolve`](15-IsBoundedMeasurable.integral_inner_convolve.md) | theorem | 257–278 | — | — | ⬜ | *not described yet* |
| 16 | [`IsBoundedMeasurable.integral_inner_translate`](16-IsBoundedMeasurable.integral_inner_translate.md) | theorem | 281–334 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `IsBoundedMeasurable.integral_smul_convolve`, `IsBoundedMeasurable.inner_convolve`](17-IsBoundedMeasurable.integral_smul_convolve-and-1-more.md) | theorems | 337–350 | — | — | ⬜ | *not described yet* |
| 18 | [`continuous_of_inner_eq`](18-continuous_of_inner_eq.md) | theorem | 353–366 | — | — | ⬜ | *not described yet* |
| 19 | [`IsIdempotentKernel.integral_mul_conj_translate`](19-IsIdempotentKernel.integral_mul_conj_translate.md) | theorem | 369–388 | — | — | ⬜ | *not described yet* |
| 20 | [`IsIdempotentKernel.isBoundedMeasurable_of_inner_eq`](20-IsIdempotentKernel.isBoundedMeasurable_of_inner_eq.md) | theorem | 391–409 | — | — | ⬜ | *not described yet* |
| 21 | [`IsIdempotentKernel.inner_convolve_eq`](21-IsIdempotentKernel.inner_convolve_eq.md) | theorem | 412–424 | — | — | ⬜ | *not described yet* |
| 22 | [`IsIdempotentKernel.norm_convolve_sq`](22-IsIdempotentKernel.norm_convolve_sq.md) | theorem | 427–449 | — | — | ⬜ | *not described yet* |
| 23 | [`IsIdempotentKernel.integrable_inner_convolve`](23-IsIdempotentKernel.integrable_inner_convolve.md) | theorem | 452–467 | — | — | ⬜ | *not described yet* |
| 24 | [`IsIdempotentKernel.integral_inner_convolve_mul`](24-IsIdempotentKernel.integral_inner_convolve_mul.md) | theorem | 470–510 | — | — | ⬜ | *not described yet* |
| 25 | [`enorm_sq_le_of_forall_mem_inner_sq_le`](25-enorm_sq_le_of_forall_mem_inner_sq_le.md) | theorem | 513–529 | — | — | ⬜ | *not described yet* |
| 26 | [`IsIdempotentKernel.enorm_integral_convolve_sq_le`](26-IsIdempotentKernel.enorm_integral_convolve_sq_le.md) | theorem | 532–579 | — | — | ⬜ | *not described yet* |
| 27 | [`IsBoundedMeasurable.memLp_two`](27-IsBoundedMeasurable.memLp_two.md) | theorem | 582–591 | — | — | ⬜ | *not described yet* |
| 28 | [`IsIdempotentKernel.apply_one_nonneg`](28-IsIdempotentKernel.apply_one_nonneg.md) | theorem | 594–604 | — | — | ⬜ | *not described yet* |
| 29 | [`IsBoundedMeasurable.lintegral_sq_convolve_convolve_le`](29-IsBoundedMeasurable.lintegral_sq_convolve_convolve_le.md) | theorem | 607–671 | — | — | ⬜ | *not described yet* |
| 30 | [`enorm_integral_besselS_mul`](30-enorm_integral_besselS_mul.md) | lemma | 674–711 | — | — | ⬜ | *not described yet* |
| 31 | [`enorm_besselS_mul`](31-enorm_besselS_mul.md) | lemma | 714–721 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bessel/Basic.lean`](../Basic.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/LargeFunction.lean`](../../../../New/Spanning/Bessel/LargeFunction.lean/README.md) · [`src/New/Spanning/Bessel/Orthonormality.lean`](../../../../New/Spanning/Bessel/Orthonormality.lean/README.md) · [`src/New/Spanning/Bessel/SobolevBound.lean`](../../../../New/Spanning/Bessel/SobolevBound.lean/README.md)
<!-- /frag:index -->
