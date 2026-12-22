<!-- frag:readme file src/Lib/General/NumberTheory/LatticeCovolumes.lean -->
# `src/Lib/General/NumberTheory/LatticeCovolumes.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 850 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [LatticeCovolumes.lean](../../../../../../src/Lib/General/NumberTheory/LatticeCovolumes.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`Filling.submoduleIndex_dvd_of_le`](02-Filling.submoduleIndex_dvd_of_le.md) | lemma | 65–81 | — | — | ⬜ | *not described yet* |
| 3 | [`ne_zero_and_le_of_dvd`](03-ne_zero_and_le_of_dvd.md) | lemma | 84–85 | — | — | ⬜ | *not described yet* |
| 4 | [`fromRows_mul_fromCols_eq_one`](04-fromRows_mul_fromCols_eq_one.md) | lemma | 88–96 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_mulVec_eq_of_orthogonal`](05-exists_mulVec_eq_of_orthogonal.md) | lemma | 99–123 | — | — | ⬜ | *not described yet* |
| 6 | [`genIndex_det_conj`](06-genIndex_det_conj.md) | lemma | 126–139 | — | — | ⬜ | *not described yet* |
| 7 | [`genIndex_det_conj_of_isIntMatrix`](07-genIndex_det_conj_of_isIntMatrix.md) | lemma | 142–155 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_isPrimitiveMatrix_mul_fromBlocks`](08-exists_isPrimitiveMatrix_mul_fromBlocks.md) | lemma | 158–174 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_preimageLattice_eq_colLattice`](09-exists_preimageLattice_eq_colLattice.md) | lemma | 177–189 | — | — | ⬜ | *not described yet* |
| 10 | [`hasLeftInv_of_genIndex_det_ne_zero`](10-hasLeftInv_of_genIndex_det_ne_zero.md) | lemma | 192–209 | — | — | ⬜ | *not described yet* |
| 11 | [`submoduleIndex_intVectors_mul_genIndex_det`](11-submoduleIndex_intVectors_mul_genIndex_det.md) | lemma | 212–228 | — | — | ⬜ | *not described yet* |
| 12 | [`one_add_fromRows_mul_fromCols_eq`](12-one_add_fromRows_mul_fromCols_eq.md) | lemma | 231–265 | — | — | ⬜ | *not described yet* |
| 13 | [`genIndex_det_orthogonal_mul_submoduleIndex_sq`](13-genIndex_det_orthogonal_mul_submoduleIndex_sq.md) | lemma | 268–333 | — | — | ⬜ | *not described yet* |
| 14 | [`Filling.jacobi_perp_discriminant`](14-Filling.jacobi_perp_discriminant.md) | lemma | 336–363 | — | — | ⬜ | *not described yet* |
| 15 | [`orthogonal_symm`](15-orthogonal_symm.md) | lemma | 366–380 | — | — | ⬜ | *not described yet* |
| 16 | [`IsQuotientBasis`](16-IsQuotientBasis.md) | structure | 383–402 | — | — | ⬜ | *not described yet* |
| 17 | [`mul_basis_mul_coord`](17-mul_basis_mul_coord.md) | lemma | 405–416 | — | — | ⬜ | *not described yet* |
| 18 | [`gram_coord`](18-gram_coord.md) | lemma | 419–436 | — | — | ⬜ | *not described yet* |
| 19 | [`isUnimodular`](19-isUnimodular.md) | lemma | 439–463 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_isQuotientBasis`](20-exists_isQuotientBasis.md) | lemma | 466–521 | — | — | ⬜ | *not described yet* |
| 21 | [`existsUnique_mul_toRealVectors_add_mem`](21-existsUnique_mul_toRealVectors_add_mem.md) | lemma | 524–561 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_fundamental_domain_classLattice`](22-exists_fundamental_domain_classLattice.md) | lemma | 564–632 | — | — | ⬜ | *not described yet* |
| 23 | [`Filling.existsUnique_mul_mem_box`](23-Filling.existsUnique_mul_mem_box.md) | lemma | 635–682 | — | — | ⬜ | *not described yet* |
| 24 | [`Filling.imSkewLattice`](24-Filling.imSkewLattice.md) | def | 685–691 | — | — | ⬜ | *not described yet* |
| 25 | [`Filling.mem_imSkewLattice`](25-Filling.mem_imSkewLattice.md) | lemma | 694–699 | — | — | ⬜ | *not described yet* |
| 26 | [`Filling.mem_imSkewLattice_iff_exists_real`](26-Filling.mem_imSkewLattice_iff_exists_real.md) | lemma | 702–727 | — | — | ⬜ | *not described yet* |
| 27 | [`Filling.exists_fundamental_domain_im_skew`](27-Filling.exists_fundamental_domain_im_skew.md) | lemma | 730–786 | — | — | ⬜ | *not described yet* |
| 28 | [`volume_fundamentalDomain_pi_basis`](28-volume_fundamentalDomain_pi_basis.md) | lemma | 789–804 | — | — | ⬜ | *not described yet* |
| 29 | [`volume_fundamentalDomain_basisOneI`](29-volume_fundamentalDomain_basisOneI.md) | lemma | 807–811 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_isAddFundamentalDomain_of_integral`](30-exists_isAddFundamentalDomain_of_integral.md) | lemma | 814–850 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Reduction/MinkowskiTheorems.lean`](../../../Adelic/Reduction/MinkowskiTheorems.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AdelicFrames.lean`](../../../Shimura/Uniformisation/AdelicFrames.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/SiegelLemma.lean`](../../../../New/Spanning/RemainingTerms/SiegelLemma.lean/README.md)
<!-- /frag:index -->
