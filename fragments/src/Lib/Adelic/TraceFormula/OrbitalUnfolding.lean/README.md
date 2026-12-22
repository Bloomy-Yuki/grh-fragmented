<!-- frag:readme file src/Lib/Adelic/TraceFormula/OrbitalUnfolding.lean -->
# `src/Lib/Adelic/TraceFormula/OrbitalUnfolding.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 701 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [OrbitalUnfolding.lean](../../../../../../src/Lib/Adelic/TraceFormula/OrbitalUnfolding.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Space.exists_kernel_form`](02-New.Space.exists_kernel_form.md) | theorem | 51–98 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `FrameClass`, `frameClass`](03-FrameClass-and-1-more.md) | definitions | 101–122 | — | — | ⬜ | *not described yet* |
| 4 | [`frameClass_eq_iff`](04-frameClass_eq_iff.md) | lemma | 125–136 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `signedClasses`, `orbitalIntegrand`, `orbitalIntegral`, `classIntegral`](05-signedClasses-and-3-more.md) | definitions | 139–167 | — | — | ⬜ | *not described yet* |
| 6 | [`mem_U_one_iff_gram_eq`](06-mem_U_one_iff_gram_eq.md) | lemma | 170–188 | — | — | ⬜ | *not described yet* |
| 7 | [`frameClass_eq_iff_mem_orbit`](07-frameClass_eq_iff_mem_orbit.md) | lemma | 191–200 | — | — | ⬜ | *not described yet* |
| 8 | [`coe_ratEmbed_fst`](08-coe_ratEmbed_fst.md) | lemma | 203–212 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `polyTerm_charpoly`, `conj_ratEmbed_mul`, `fixesLeft_orbitalIntegrand`, `measurable_orbitalIntegrand`](09-polyTerm_charpoly-and-3-more.md) | theorems | 215–242 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_frameClass_eq_of_classIntegral_ne_zero`](10-exists_frameClass_eq_of_classIntegral_ne_zero.md) | lemma | 245–255 | — | — | ⬜ | *not described yet* |
| 11 | [`inner_kernel_form`](11-inner_kernel_form.md) | lemma | 258–295 | — | — | ⬜ | *not described yet* |
| 12 | [`tsum_kernel_eq_sum`](12-tsum_kernel_eq_sum.md) | theorem | 298–320 | — | — | ⬜ | *not described yet* |
| 13 | [`partialKernel_convIndicator_eq_sum`](13-partialKernel_convIndicator_eq_sum.md) | theorem | 323–357 | — | — | ⬜ | *not described yet* |
| 14 | [`volume_mul_trace_eq`](14-volume_mul_trace_eq.md) | theorem | 360–384 | — | — | ⬜ | *not described yet* |
| 15 | [`lintegral_tsum_polyTerm_lt_top`](15-lintegral_tsum_polyTerm_lt_top.md) | lemma | 387–408 | — | — | ⬜ | *not described yet* |
| 16 | [`hasSum_classIntegral`](16-hasSum_classIntegral.md) | theorem | 411–426 | — | — | ⬜ | *not described yet* |
| 17 | [`orbitalIntegral_unfold`](17-orbitalIntegral_unfold.md) | theorem | 429–459 | — | — | ⬜ | *not described yet* |
| 18 | [`row_mul_eq_smul_of_commute`](18-row_mul_eq_smul_of_commute.md) | lemma | 462–487 | — | — | ⬜ | *not described yet* |
| 19 | [`abs_log_norm_mul_sub_le`](19-abs_log_norm_mul_sub_le.md) | lemma | 490–510 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `tripleMeasure`, `tripleKernel`, `tripleRotate`](20-tripleMeasure-and-2-more.md) | definitions | 513–531 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `tripleKernel_tripleRotate`, `tripleKernel_ratEmbed_mul`, `measurable_tripleKernel`](21-tripleKernel_tripleRotate-and-2-more.md) | theorems | 534–553 | — | — | ⬜ | *not described yet* |
| 22 | [`integral_comp_tripleRotate`](22-integral_comp_tripleRotate.md) | lemma | 556–595 | — | — | ⬜ | *not described yet* |
| 23 | [`integrable_mul_tripleKernel`](23-integrable_mul_tripleKernel.md) | lemma | 598–652 | — | — | ⬜ | *not described yet* |
| 24 | [`integral_tripleMeasure`](24-integral_tripleMeasure.md) | lemma | 655–665 | — | — | ⬜ | *not described yet* |
| 25 | [`integral_mul_tripleKernel_mul`](25-integral_mul_tripleKernel_mul.md) | lemma | 668–701 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/TraceFormula/ChangingSigns.lean`](../ChangingSigns.lean/README.md) · [`src/Lib/Adelic/TraceFormula/ReduciblePolynomials.lean`](../ReduciblePolynomials.lean/README.md) · [`src/Lib/Weil/Periods/Grading.lean`](../../../Weil/Periods/Grading.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/TraceComparison.lean`](../TraceComparison.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/DeepLevelVanishing.lean`](../../../../New/Determinant/AuxiliaryForms/DeepLevelVanishing.lean/README.md)
<!-- /frag:index -->
