<!-- frag:readme file src/Lib/Adelic/TraceFormula/Convergence.lean -->
# `src/Lib/Adelic/TraceFormula/Convergence.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 518 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [Convergence.lean](../../../../../../src/Lib/Adelic/TraceFormula/Convergence.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–39 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `norm_tsum_le_of_tsum_enorm_le`, `add_le_of_thirteen_mul_cube_le`, `eight_mul_sq_lt_of_thirteen_mul_cube_le`](02-norm_tsum_le_of_tsum_enorm_le-and-2-more.md) | theorems | 42–58 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `kernelTerm`, `polyTerm`, `irreducibleTerm`](03-kernelTerm-and-2-more.md) | definitions | 61–82 | — | — | ⬜ | *not described yet* |
| 4 | [`polyTerm_eq_kernelTerm_indicator`](04-polyTerm_eq_kernelTerm_indicator.md) | lemma | 85–94 | — | — | ⬜ | *not described yet* |
| 5 | [`partialKernel`](05-partialKernel.md) | def | 97–99 | — | — | ⬜ | *not described yet* |
| 6 | [`measurable_kernelTerm`](06-measurable_kernelTerm.md) | lemma | 102–108 | — | — | ⬜ | *not described yet* |
| 7 | [`partialKernel_ratEmbed_mul`](07-partialKernel_ratEmbed_mul.md) | lemma | 111–124 | — | — | ⬜ | *not described yet* |
| 8 | [`hasLevel_partialKernel`](08-hasLevel_partialKernel.md) | lemma | 127–139 | — | — | ⬜ | *not described yet* |
| 9 | [`integral_mul_kernelTerm`](09-integral_mul_kernelTerm.md) | lemma | 142–157 | — | — | ⬜ | *not described yet* |
| 10 | [`realConv_partialKernel`](10-realConv_partialKernel.md) | lemma | 160–185 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `CuspFrame.isIsotropicFrame`, `height_le_pow_mul_height`](11-CuspFrame.isIsotropicFrame-and-1-more.md) | theorems | 188–201 | — | — | ⬜ | *not described yet* |
| 12 | [`norm_mul_le_majorant`](12-norm_mul_le_majorant.md) | lemma | 204–215 | — | — | ⬜ | *not described yet* |
| 13 | [`majorant_le_pow_mul`](13-majorant_le_pow_mul.md) | lemma | 218–234 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_tsum_enorm_kernelTerm_le`](14-exists_tsum_enorm_kernelTerm_le.md) | theorem | 238–279 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_tsum_enorm_kernelTerm_le_height`](15-exists_tsum_enorm_kernelTerm_le_height.md) | theorem | 282–296 | — | — | ⬜ | *not described yet* |
| 16 | [`summable_kernelTerm`](16-summable_kernelTerm.md) | theorem | 299–309 | — | — | ⬜ | *not described yet* |
| 17 | [`summable_polyTerm`](17-summable_polyTerm.md) | theorem | 312–320 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_tsum_enorm_kernelTerm_le_of_notMem`](18-exists_tsum_enorm_kernelTerm_le_of_notMem.md) | theorem | 323–371 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_tsum_enorm_irreducibleTerm_le`](19-exists_tsum_enorm_irreducibleTerm_le.md) | theorem | 374–404 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_norm_partialKernel_spanStabilizer_le`](20-exists_norm_partialKernel_spanStabilizer_le.md) | theorem | 407–463 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_norm_tsum_polyTerm_le`](21-exists_norm_tsum_polyTerm_le.md) | theorem | 466–518 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/Cuspidality.lean`](../../AutomorphicForms/Cuspidality.lean/README.md) · [`src/Lib/Adelic/TraceFormula/IsotropicStabiliser.lean`](../IsotropicStabiliser.lean/README.md) · [`src/Lib/Adelic/TraceFormula/KernelBound.lean`](../KernelBound.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/ReduciblePolynomials.lean`](../ReduciblePolynomials.lean/README.md)
<!-- /frag:index -->
