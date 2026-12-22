<!-- frag:readme file src/New/UpperBound/ElementaryDivisors/Edges.lean -->
# `src/New/UpperBound/ElementaryDivisors/Edges.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 871 · **Fragments:** 41 · **Reviewed:** 0/41 · **Source:** [Edges.lean](../../../../../../src/New/UpperBound/ElementaryDivisors/Edges.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [`ParahoricCosets`](02-ParahoricCosets.md) | abbrev | 63–69 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_mul_inv_eq_mul_diagonal`](03-exists_mul_inv_eq_mul_diagonal.md) | lemma | 72–91 | — | — | ⬜ | *not described yet* |
| 4 | [`card_le_mul_finrank_of_dual_rows`](04-card_le_mul_finrank_of_dual_rows.md) | lemma | 94–117 | — | — | ⬜ | *not described yet* |
| 5 | [`prod_dvd_pow_sum_card`](05-prod_dvd_pow_sum_card.md) | lemma | 120–137 | — | — | ⬜ | *not described yet* |
| 6 | [`pow_sub_dvd_of_pow_dvd_pow_mul`](06-pow_sub_dvd_of_pow_dvd_pow_mul.md) | lemma | 140–146 | — | — | ⬜ | *not described yet* |
| 7 | [`dividedPowerCoeff`](07-dividedPowerCoeff.md) | def | 149–160 | — | — | ⬜ | *not described yet* |
| 8 | [`dividedPowerCoeff_eq_prod_multinomial`](08-dividedPowerCoeff_eq_prod_multinomial.md) | lemma | 163–171 | — | — | ⬜ | *not described yet* |
| 9 | [`monomialLattice`](09-monomialLattice.md) | def | 174–179 | — | — | ⬜ | *not described yet* |
| 10 | [`dividedPowerLattice`](10-dividedPowerLattice.md) | def | 182–188 | — | — | ⬜ | *not described yet* |
| 11 | [`dividedPowerLattice_le_monomialLattice`](11-dividedPowerLattice_le_monomialLattice.md) | theorem | 191–197 | — | — | ⬜ | *not described yet* |
| 12 | [`symPowMatrix_mul_multinomial`](12-symPowMatrix_mul_multinomial.md) | lemma | 200–221 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_translatesIn_iff`](13-mem_translatesIn_iff.md) | lemma | 224–235 | — | — | ⬜ | *not described yet* |
| 14 | [`residue_mem_translatesIn`](14-residue_mem_translatesIn.md) | lemma | 238–250 | — | — | ⬜ | *not described yet* |
| 15 | [`polyAction_map_monomial`](15-polyAction_map_monomial.md) | lemma | 253–266 | — | — | ⬜ | *not described yet* |
| 16 | [`polyAction_mem_monomialLattice`](16-polyAction_mem_monomialLattice.md) | theorem | 269–285 | — | — | ⬜ | *not described yet* |
| 17 | [`polyAction_mem_dividedPowerLattice`](17-polyAction_mem_dividedPowerLattice.md) | theorem | 288–317 | — | — | ⬜ | *not described yet* |
| 18 | [`depthScaling`](18-depthScaling.md) | def | 320–328 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `depthScaling_mulVec_apply`, `depthScaling_eq_kroneckerPi`](19-depthScaling_mulVec_apply-and-1-more.md) | theorems | 331–344 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_depthScaling_mul_letterRep_eq`](20-exists_depthScaling_mul_letterRep_eq.md) | lemma | 347–377 | — | — | ⬜ | *not described yet* |
| 21 | [`letterMatrix_eq_zero_of_mem_levi`](21-letterMatrix_eq_zero_of_mem_levi.md) | lemma | 380–387 | — | — | ⬜ | *not described yet* |
| 22 | [`commute_depthScaling_letterRep`](22-commute_depthScaling_letterRep.md) | lemma | 390–412 | — | — | ⬜ | *not described yet* |
| 23 | [`allEdgesForms`](23-allEdgesForms.md) | def | 415–437 | — | — | ⬜ | *not described yet* |
| 24 | [`depthScaling_mulVec_mem_allEdgesForms`](24-depthScaling_mulVec_mem_allEdgesForms.md) | lemma | 440–444 | — | — | ⬜ | *not described yet* |
| 25 | [Short definitions: `multinomialExponent`, `IsEdgePairing`](25-multinomialExponent-and-1-more.md) | definitions | 447–466 | — | — | ⬜ | *not described yet* |
| 26 | [`IsEdgePairing.dotProduct_letterRep_mulVec`](26-IsEdgePairing.dotProduct_letterRep_mulVec.md) | lemma | 469–480 | — | — | ⬜ | *not described yet* |
| 27 | [`IsEdgePairing.pairing_mul_eq_pow_mul_dotProduct`](27-IsEdgePairing.pairing_mul_eq_pow_mul_dotProduct.md) | lemma | 483–491 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_isEdgePairing`](28-exists_isEdgePairing.md) | lemma | 494–527 | — | — | ⬜ | *not described yet* |
| 29 | [`edgeRestriction`](29-edgeRestriction.md) | def | 530–543 | — | — | ⬜ | *not described yet* |
| 30 | [`originFunctions`](30-originFunctions.md) | def | 546–561 | — | — | ⬜ | *not described yet* |
| 31 | [`edgeRestriction_mulVec_apply`](31-edgeRestriction_mulVec_apply.md) | lemma | 564–574 | — | — | ⬜ | *not described yet* |
| 32 | [`transpose_edgeRestriction_mulVec`](32-transpose_edgeRestriction_mulVec.md) | lemma | 577–585 | — | — | ⬜ | *not described yet* |
| 33 | [`dvd_depthScaling_mulVec_of_dvd_edgeRestriction`](33-dvd_depthScaling_mulVec_of_dvd_edgeRestriction.md) | lemma | 588–614 | — | — | ⬜ | *not described yet* |
| 34 | [`apply_mem_allEdgesForms`](34-apply_mem_allEdgesForms.md) | lemma | 617–634 | — | — | ⬜ | *not described yet* |
| 35 | [`dvd_of_forall_dvd_mul_inv_apply`](35-dvd_of_forall_dvd_mul_inv_apply.md) | lemma | 637–643 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_originFunctions_factorization_det_dvd`](36-exists_originFunctions_factorization_det_dvd.md) | lemma | 646–718 | — | — | ⬜ | *not described yet* |
| 37 | [`mulVec_mulVec_eq_self_of_mem_originFunctions`](37-mulVec_mulVec_eq_self_of_mem_originFunctions.md) | lemma | 721–743 | — | — | ⬜ | *not described yet* |
| 38 | [`pow_add_dvd_of_le_defect`](38-pow_add_dvd_of_le_defect.md) | lemma | 746–792 | — | — | ⬜ | *not described yet* |
| 39 | [`pow_dvd_letterRep_mulVec_of_mem_allEdgesForms`](39-pow_dvd_letterRep_mulVec_of_mem_allEdgesForms.md) | lemma | 795–822 | — | — | ⬜ | *not described yet* |
| 40 | [`allEdgesForms_le_defectConditions`](40-allEdgesForms_le_defectConditions.md) | lemma | 825–836 | — | — | ⬜ | *not described yet* |
| 41 | [`IsEdgePairing.pow_dvd_pairing_letterRep`](41-IsEdgePairing.pow_dvd_pairing_letterRep.md) | lemma | 839–871 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/HermiteForm.lean`](../../../../Lib/General/LinearAlgebra/HermiteForm.lean/README.md) · [`src/Lib/LocalGL/Green/HallAlgebra.lean`](../../../../Lib/LocalGL/Green/HallAlgebra.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/InvariantAverage.lean`](../InvariantAverage.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/RootLemma.lean`](../RootLemma.lean/README.md)

**Used by files:** [`src/New/UpperBound/ElementaryDivisors/AveragingMap.lean`](../AveragingMap.lean/README.md)
<!-- /frag:index -->
