<!-- frag:readme file src/Lib/Adelic/TraceFormula/FibreIntegral.lean -->
# `src/Lib/Adelic/TraceFormula/FibreIntegral.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 641 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [FibreIntegral.lean](../../../../../../src/Lib/Adelic/TraceFormula/FibreIntegral.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–39 | — | — | ⬜ | *not described yet* |
| 2 | [`TestFunction.conjugate`](02-TestFunction.conjugate.md) | def | 42–44 | — | — | ⬜ | *not described yet* |
| 3 | [`TestFunction.conjugate_apply`](03-TestFunction.conjugate_apply.md) | lemma | 47–50 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `TestFunction.isSmoothRep_conjugate`, `TestFunction.eval`](04-TestFunction.isSmoothRep_conjugate-and-1-more.md) | definitions | 53–70 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `TestFunction.eval_apply`, `TestFunction.isLocallyConstant`, `TestFunction.hasCompactSupport`, `TestFunction.integrable`](05-TestFunction.eval_apply-and-3-more.md) | theorems | 73–86 | — | — | ⬜ | *not described yet* |
| 6 | [`TestFunction.tensor`](06-TestFunction.tensor.md) | def | 89–101 | — | — | ⬜ | *not described yet* |
| 7 | [`TestFunction.tensor_apply`](07-TestFunction.tensor_apply.md) | lemma | 104–106 | — | — | ⬜ | *not described yet* |
| 8 | [`TestFunction.partialApply`](08-TestFunction.partialApply.md) | def | 109–112 | — | — | ⬜ | *not described yet* |
| 9 | [`TestFunction.integrable_prodMk_left`](09-TestFunction.integrable_prodMk_left.md) | lemma | 115–121 | — | — | ⬜ | *not described yet* |
| 10 | [`TestFunction.setIndicator`](10-TestFunction.setIndicator.md) | def | 124–129 | — | — | ⬜ | *not described yet* |
| 11 | [`TestFunction.setIndicator_apply`](11-TestFunction.setIndicator_apply.md) | lemma | 132–136 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_isCompact_isOpen_superset_subset`](12-exists_isCompact_isOpen_superset_subset.md) | lemma | 139–155 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_isCompact_isOpen_preimage_eq`](13-exists_isCompact_isOpen_preimage_eq.md) | lemma | 158–173 | — | — | ⬜ | *not described yet* |
| 14 | [`TestFunction.exists_extension`](14-TestFunction.exists_extension.md) | theorem | 176–203 | — | — | ⬜ | *not described yet* |
| 15 | [`IsInvariantDistribution`](15-IsInvariantDistribution.md) | structure | 206–216 | — | — | ⬜ | *not described yet* |
| 16 | [`IsInvariantDistribution.map_compactMean`](16-IsInvariantDistribution.map_compactMean.md) | lemma | 219–229 | — | — | ⬜ | *not described yet* |
| 17 | [`TestFunction.sum_compactMean_conjugate_eq_zero`](17-TestFunction.sum_compactMean_conjugate_eq_zero.md) | lemma | 232–250 | — | — | ⬜ | *not described yet* |
| 18 | [`TestFunction.exists_isOpen_subgroup_forall_mul_right_eq`](18-TestFunction.exists_isOpen_subgroup_forall_mul_right_eq.md) | lemma | 253–276 | — | — | ⬜ | *not described yet* |
| 19 | [`TestFunction.exists_eq_sum_tensor`](19-TestFunction.exists_eq_sum_tensor.md) | lemma | 279–316 | — | — | ⬜ | *not described yet* |
| 20 | [`TestFunction.map_eq_zero_of_integral_eq_zero`](20-TestFunction.map_eq_zero_of_integral_eq_zero.md) | theorem | 319–356 | — | — | ⬜ | *not described yet* |
| 21 | [`IsSlice`](21-IsSlice.md) | structure | 359–376 | — | — | ⬜ | *not described yet* |
| 22 | [`IsSlice.conj_mem`](22-IsSlice.conj_mem.md) | lemma | 379–385 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `fibreIntegral`, `IsImage`](23-fibreIntegral-and-1-more.md) | definitions | 388–402 | — | — | ⬜ | *not described yet* |
| 24 | [`isLocallyConstant_fibreIntegral`](24-isLocallyConstant_fibreIntegral.md) | lemma | 405–418 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_image_tsupport_of_fibreIntegral_ne_zero`](25-mem_image_tsupport_of_fibreIntegral_ne_zero.md) | lemma | 421–429 | — | — | ⬜ | *not described yet* |
| 26 | [`IsImage.smul`](26-IsImage.smul.md) | lemma | 432–433 | — | — | ⬜ | *not described yet* |
| 27 | [`IsImage.conjugate`](27-IsImage.conjugate.md) | lemma | 436–449 | — | — | ⬜ | *not described yet* |
| 28 | [`IsSlice.isImage_zero`](28-IsSlice.isImage_zero.md) | lemma | 452–457 | — | — | ⬜ | *not described yet* |
| 29 | [`IsInvariantDistribution.eq_of_isImage`](29-IsInvariantDistribution.eq_of_isImage.md) | lemma | 460–471 | — | — | ⬜ | *not described yet* |
| 30 | [`fibreIntegral_mul_conj`](30-fibreIntegral_mul_conj.md) | lemma | 474–482 | — | — | ⬜ | *not described yet* |
| 31 | [`TestFunction.integrable_mul_conj`](31-TestFunction.integrable_mul_conj.md) | lemma | 485–495 | — | — | ⬜ | *not described yet* |
| 32 | [`IsImage.add`](32-IsImage.add.md) | lemma | 498–506 | — | — | ⬜ | *not described yet* |
| 33 | [`IsSlice.fibreIntegral_conj_eq`](33-IsSlice.fibreIntegral_conj_eq.md) | lemma | 509–518 | — | — | ⬜ | *not described yet* |
| 34 | [`IsSlice.isLocallyConstant_fibreIntegral_conj`](34-IsSlice.isLocallyConstant_fibreIntegral_conj.md) | lemma | 521–551 | — | — | ⬜ | *not described yet* |
| 35 | [`IsSlice.exists_isImage`](35-IsSlice.exists_isImage.md) | theorem | 554–588 | — | — | ⬜ | *not described yet* |
| 36 | [`IsInvariantDistribution.exists_linearMap_eq_of_isImage`](36-IsInvariantDistribution.exists_linearMap_eq_of_isImage.md) | lemma | 591–611 | — | — | ⬜ | *not described yet* |
| 37 | [`IsInvariantDistribution.eq_zero_of_isImage`](37-IsInvariantDistribution.eq_zero_of_isImage.md) | theorem | 614–641 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/TraceFormula/TestFunction.lean`](../TestFunction.lean/README.md) · [`src/Lib/DiscreteSeries/Haar/CayleyChart.lean`](../../../DiscreteSeries/Haar/CayleyChart.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/CoprimeFactors.lean`](../CoprimeFactors.lean/README.md)
<!-- /frag:index -->
