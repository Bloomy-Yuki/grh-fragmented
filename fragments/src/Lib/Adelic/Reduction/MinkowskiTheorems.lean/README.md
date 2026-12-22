<!-- frag:readme file src/Lib/Adelic/Reduction/MinkowskiTheorems.lean -->
# `src/Lib/Adelic/Reduction/MinkowskiTheorems.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 791 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [MinkowskiTheorems.lean](../../../../../../src/Lib/Adelic/Reduction/MinkowskiTheorems.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`lintegral_encard_rat_points`](02-lintegral_encard_rat_points.md) | lemma | 59–81 | — | — | ⬜ | *not described yet* |
| 3 | [`volume_pi_ball_prod_integral`](03-volume_pi_ball_prod_integral.md) | lemma | 84–100 | — | — | ⬜ | *not described yet* |
| 4 | [`minkowski_first`](04-minkowski_first.md) | lemma | 103–140 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_ne_zero_inv_mulVec_mem`](05-exists_ne_zero_inv_mulVec_mem.md) | lemma | 143–157 | — | — | ⬜ | *not described yet* |
| 6 | [`twoAtInfinity`](06-twoAtInfinity.md) | def | 160–174 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `sum_norm_sq_mulVec_of_isometry`, `ideleAbs_det_mkAdelicGL`](07-sum_norm_sq_mulVec_of_isometry-and-1-more.md) | theorems | 177–194 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `dyadicDiag`, `profileBases`](08-dyadicDiag-and-1-more.md) | definitions | 197–206 | — | — | ⬜ | *not described yet* |
| 9 | [`isCompact_closedBall_prod_integral`](09-isCompact_closedBall_prod_integral.md) | lemma | 209–213 | — | — | ⬜ | *not described yet* |
| 10 | [`ideleAbs_det_dyadicDiag`](10-ideleAbs_det_dyadicDiag.md) | lemma | 216–225 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `ideleAbs_det_dyadicDiag_natCast`, `dyadicDiag_inv_mem`, `dyadicDiag_inv_mulVec_apply`, `ideleAbs_det_map_toAdele`](11-ideleAbs_det_dyadicDiag_natCast-and-3-more.md) | theorems | 228–258 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_min_of_finite_le`](12-exists_min_of_finite_le.md) | lemma | 261–271 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_successive_minima`](13-exists_successive_minima.md) | lemma | 274–309 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `frameLattice`, `frameLength`](14-frameLattice-and-1-more.md) | definitions | 312–321 | — | — | ⬜ | *not described yet* |
| 15 | [`norm_apply_le_frameLength`](15-norm_apply_le_frameLength.md) | lemma | 324–329 | — | — | ⬜ | *not described yet* |
| 16 | [`span_frameLattice`](16-span_frameLattice.md) | lemma | 332–343 | — | — | ⬜ | *not described yet* |
| 17 | [`finite_frameLattice_of_frameLength_le`](17-finite_frameLattice_of_frameLength_le.md) | lemma | 346–359 | — | — | ⬜ | *not described yet* |
| 18 | [`frameLength_pos`](18-frameLength_pos.md) | lemma | 362–374 | — | — | ⬜ | *not described yet* |
| 19 | [`sum_norm_sq_mulVec_lt_of_blockTriangular`](19-sum_norm_sq_mulVec_lt_of_blockTriangular.md) | lemma | 377–403 | — | — | ⬜ | *not described yet* |
| 20 | [`frameLength_sq`](20-frameLength_sq.md) | lemma | 406–417 | — | — | ⬜ | *not described yet* |
| 21 | [`frameLength_sq_lt_of_blockTriangular`](21-frameLength_sq_lt_of_blockTriangular.md) | lemma | 420–443 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `norm_det_eq_of_orthonormal_inv_mul`, `norm_det_sq_eq_of_orthonormal_inv_mul`](22-norm_det_eq_of_orthonormal_inv_mul-and-1-more.md) | theorems | 446–460 | — | — | ⬜ | *not described yet* |
| 23 | [`ideleAbs_det_mul_prod_eq`](23-ideleAbs_det_mul_prod_eq.md) | lemma | 463–490 | — | — | ⬜ | *not described yet* |
| 24 | [`ideleAbs_det_mul_prod_le_of_le_frameLength`](24-ideleAbs_det_mul_prod_le_of_le_frameLength.md) | lemma | 493–560 | — | — | ⬜ | *not described yet* |
| 25 | [`minkowski_second_theorem`](25-minkowski_second_theorem.md) | theorem | 563–618 | — | — | ⬜ | *not described yet* |
| 26 | [`_root_.New.exists_basis_frameLength_le_two_zpow`](26-_root_.New.exists_basis_frameLength_le_two_zpow.md) | theorem | 621–665 | — | — | ⬜ | *not described yet* |
| 27 | [`tsum_prod_le_prod_tsum`](27-tsum_prod_le_prod_tsum.md) | lemma | 668–681 | — | — | ⬜ | *not described yet* |
| 28 | [`dyadicDiag_toNat_inv_mulVec_add_mem`](28-dyadicDiag_toNat_inv_mulVec_add_mem.md) | lemma | 684–710 | — | — | ⬜ | *not described yet* |
| 29 | [`encard_le_of_dyadic_box`](29-encard_le_of_dyadic_box.md) | lemma | 713–755 | — | — | ⬜ | *not described yet* |
| 30 | [`New.Core.exists_eq_zero_of_zpow_mul_mem`](30-New.Core.exists_eq_zero_of_zpow_mul_mem.md) | lemma | 758–791 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/PolarDecomposition.lean`](../../../General/LinearAlgebra/PolarDecomposition.lean/README.md) · [`src/Lib/General/NumberTheory/FrobeniusOrbits.lean`](../../../General/NumberTheory/FrobeniusOrbits.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Reduction/FiniteVolume.lean`](../FiniteVolume.lean/README.md) · [`src/Lib/General/NumberTheory/LatticeCovolumes.lean`](../../../General/NumberTheory/LatticeCovolumes.lean/README.md)
<!-- /frag:index -->
