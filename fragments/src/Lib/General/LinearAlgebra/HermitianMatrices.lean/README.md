<!-- frag:readme file src/Lib/General/LinearAlgebra/HermitianMatrices.lean -->
# `src/Lib/General/LinearAlgebra/HermitianMatrices.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 438 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [HermitianMatrices.lean](../../../../../../src/Lib/General/LinearAlgebra/HermitianMatrices.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–37 | — | — | ⬜ | *not described yet* |
| 2 | [`New.norm_det_le_norm_det_of_posSemidef`](02-New.norm_det_le_norm_det_of_posSemidef.md) | lemma | 40–48 | — | — | ⬜ | *not described yet* |
| 3 | [`New.norm_det_sq_le_of_posSemidef`](03-New.norm_det_sq_le_of_posSemidef.md) | lemma | 51–74 | — | — | ⬜ | *not described yet* |
| 4 | [`New.exists_lowerTriangular_conjTranspose_mul_mul_eq_one`](04-New.exists_lowerTriangular_conjTranspose_mul_mul_eq_one.md) | lemma | 77–108 | — | — | ⬜ | *not described yet* |
| 5 | [`principalMinor`](05-principalMinor.md) | def | 111–134 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_principalMinor_le_pow`](06-norm_principalMinor_le_pow.md) | theorem | 137–161 | — | — | ⬜ | *not described yet* |
| 7 | [`principalMinor_eq_det`](07-principalMinor_eq_det.md) | theorem | 164–184 | — | — | ⬜ | *not described yet* |
| 8 | [`principalMinor_fromBlocks`](08-principalMinor_fromBlocks.md) | lemma | 187–197 | — | — | ⬜ | *not described yet* |
| 9 | [`principalMinor_blockDiagonal`](09-principalMinor_blockDiagonal.md) | theorem | 200–210 | — | — | ⬜ | *not described yet* |
| 10 | [`jacobi_complementary_minor`](10-jacobi_complementary_minor.md) | theorem | 213–227 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `continuous_principalMinor`, `principalMinor_of_forall`, `DiscreteSeries.principalMinor_of_forall_not`, `principalMinor_one`, `principalMinor_transpose`, `principalMinor_conjTranspose`, `principalMinor_mul`, `principalMinor_submatrix`](11-continuous_principalMinor-and-7-more.md) | theorems | 230–274 | — | — | ⬜ | *not described yet* |
| 12 | [`U.principalMinor_coe_inv`](12-U.principalMinor_coe_inv.md) | theorem | 277–297 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `U.principalMinor_compl`, `norm_det_le_norm_pow`](13-U.principalMinor_compl-and-1-more.md) | theorems | 300–316 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `IsHermitianInvolution`, `instance : IsHermitianInvolution (signMatrix ε)`, `instance : IsHermitianInvolution (n`](14-IsHermitianInvolution-and-2-more.md) | definitions | 319–350 | — | — | ⬜ | *not described yet* |
| 15 | [`IsHermitianInvolution.det_ne_zero`](15-IsHermitianInvolution.det_ne_zero.md) | theorem | 353–354 | — | — | ⬜ | *not described yet* |
| 16 | [`skewOfReal`](16-skewOfReal.md) | def | 357–369 | — | — | ⬜ | *not described yet* |
| 17 | [`skewCoords`](17-skewCoords.md) | def | 372–384 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `IsHermitianInvolution.isUnit`, `IsHermitianInvolution.mem_unitary`, `U.norm_det`](18-IsHermitianInvolution.isUnit-and-2-more.md) | theorems | 387–412 | — | — | ⬜ | *not described yet* |
| 19 | [`U.norm_inv`](19-U.norm_inv.md) | theorem | 415–425 | — | — | ⬜ | *not described yet* |
| 20 | [`U.one_le_norm`](20-U.one_le_norm.md) | theorem | 428–438 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Analysis/GaussianIntegral.lean`](../../Analysis/GaussianIntegral.lean/README.md) · [`src/Lib/General/Groups/CongruenceSubgroups.lean`](../../Groups/CongruenceSubgroups.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Witt/SmoothWitt.lean`](../../../Adelic/Witt/SmoothWitt.lean/README.md) · [`src/Lib/DiscreteSeries/CuspKernel.lean`](../../../DiscreteSeries/CuspKernel.lean/README.md) · [`src/Lib/DiscreteSeries/Haar/CayleyChart.lean`](../../../DiscreteSeries/Haar/CayleyChart.lean/README.md) · [`src/Lib/Weil/Fock/Basic.lean`](../../../Weil/Fock/Basic.lean/README.md)
<!-- /frag:index -->
