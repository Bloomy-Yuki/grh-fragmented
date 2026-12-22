<!-- frag:readme file src/New/Spanning/RemainingTerms/Discriminants.lean -->
# `src/New/Spanning/RemainingTerms/Discriminants.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 802 · **Fragments:** 42 · **Reviewed:** 0/42 · **Source:** [Discriminants.lean](../../../../../../src/New/Spanning/RemainingTerms/Discriminants.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–29 | — | — | ⬜ | *not described yet* |
| 2 | [`submoduleZeta`](02-submoduleZeta.md) | def | 32–35 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `cardQuot_comap`, `cardQuot_comap_of_surjective`, `submoduleZeta_anti`](03-cardQuot_comap-and-2-more.md) | theorems | 38–52 | — | — | ⬜ | *not described yet* |
| 4 | [`tsum_relIndex_range_le_submoduleZeta`](04-tsum_relIndex_range_le_submoduleZeta.md) | lemma | 55–74 | — | — | ⬜ | *not described yet* |
| 5 | [`submoduleZeta_le_of_surjective`](05-submoduleZeta_le_of_surjective.md) | lemma | 77–89 | — | — | ⬜ | *not described yet* |
| 6 | [`cardQuot_eq_cardQuot_map_fst_mul_comap_inr`](06-cardQuot_eq_cardQuot_map_fst_mul_comap_inr.md) | lemma | 92–106 | — | — | ⬜ | *not described yet* |
| 7 | [`eq_span_sup_of_map_fst_eq_span`](07-eq_span_sup_of_map_fst_eq_span.md) | lemma | 109–123 | — | — | ⬜ | *not described yet* |
| 8 | [`tsum_quotient_cardQuot_inv_pow`](08-tsum_quotient_cardQuot_inv_pow.md) | lemma | 126–134 | — | — | ⬜ | *not described yet* |
| 9 | [`submoduleZeta_prod_le`](09-submoduleZeta_prod_le.md) | lemma | 137–184 | — | — | ⬜ | *not described yet* |
| 10 | [`submoduleZeta_pi_le`](10-submoduleZeta_pi_le.md) | lemma | 187–210 | — | — | ⬜ | *not described yet* |
| 11 | [`colLattice_mul`](11-colLattice_mul.md) | lemma | 213–220 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_isIntMatrix_mul_eq`](12-exists_isIntMatrix_mul_eq.md) | lemma | 223–231 | — | — | ⬜ | *not described yet* |
| 13 | [`colLattice_mul_le`](13-colLattice_mul_le.md) | lemma | 234–240 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_range_eq_colLattice`](14-exists_range_eq_colLattice.md) | lemma | 243–256 | — | — | ⬜ | *not described yet* |
| 15 | [`_root_.New.IsValuationPair.exists_square_colLattice_eq`](15-_root_.New.IsValuationPair.exists_square_colLattice_eq.md) | lemma | 259–287 | — | — | ⬜ | *not described yet* |
| 16 | [`_root_.New.IsValuationPair.isBezout`](16-_root_.New.IsValuationPair.isBezout.md) | lemma | 290–312 | — | — | ⬜ | *not described yet* |
| 17 | [`IsLatticeOfRank`](17-IsLatticeOfRank.md) | def | 315–324 | — | — | ⬜ | *not described yet* |
| 18 | [`discriminant`](18-discriminant.md) | def | 327–336 | — | — | ⬜ | *not described yet* |
| 19 | [`hasLeftInv_finAdeleMatrix_mul`](19-hasLeftInv_finAdeleMatrix_mul.md) | lemma | 339–348 | — | — | ⬜ | *not described yet* |
| 20 | [`genIndex_det_gram_eq_of_colLattice_eq`](20-genIndex_det_gram_eq_of_colLattice_eq.md) | lemma | 351–375 | — | — | ⬜ | *not described yet* |
| 21 | [`discriminant_colLattice`](21-discriminant_colLattice.md) | lemma | 378–395 | — | — | ⬜ | *not described yet* |
| 22 | [`det_gram_ne_zero`](22-det_gram_ne_zero.md) | lemma | 398–414 | — | — | ⬜ | *not described yet* |
| 23 | [`IsLatticeOfRank.discriminant_pos`](23-IsLatticeOfRank.discriminant_pos.md) | lemma | 417–433 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_colLattice_fromCols_eq`](24-exists_colLattice_fromCols_eq.md) | lemma | 436–464 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_colLattice_eq_of_submoduleIndex_ne_zero`](25-exists_colLattice_eq_of_submoduleIndex_ne_zero.md) | lemma | 467–500 | — | — | ⬜ | *not described yet* |
| 26 | [`sqrt_genIndex_det_gram_mul`](26-sqrt_genIndex_det_gram_mul.md) | lemma | 503–512 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_colLattice_mul_eq_of_le`](27-exists_colLattice_mul_eq_of_le.md) | lemma | 515–541 | — | — | ⬜ | *not described yet* |
| 28 | [`IsLatticeOfRank.of_submoduleIndex_ne_zero`](28-IsLatticeOfRank.of_submoduleIndex_ne_zero.md) | lemma | 544–554 | — | — | ⬜ | *not described yet* |
| 29 | [`IsLatticeOfRank.discriminant_eq_mul_submoduleIndex`](29-IsLatticeOfRank.discriminant_eq_mul_submoduleIndex.md) | lemma | 557–575 | — | — | ⬜ | *not described yet* |
| 30 | [`IsLatticeOfRank.of_le_and_discriminant_eq_mul_index`](30-IsLatticeOfRank.of_le_and_discriminant_eq_mul_index.md) | lemma | 578–584 | — | — | ⬜ | *not described yet* |
| 31 | [`colLattice_le_preimageLattice_iff`](31-colLattice_le_preimageLattice_iff.md) | lemma | 587–595 | — | — | ⬜ | *not described yet* |
| 32 | [`map_colLattice_finAdeleMatrix_mul`](32-map_colLattice_finAdeleMatrix_mul.md) | lemma | 598–609 | — | — | ⬜ | *not described yet* |
| 33 | [`IsLatticeOfRank.map_of_hasLeftInv`](33-IsLatticeOfRank.map_of_hasLeftInv.md) | lemma | 612–622 | — | — | ⬜ | *not described yet* |
| 34 | [`IsLatticeOfRank.discriminant_map_of_unitary`](34-IsLatticeOfRank.discriminant_map_of_unitary.md) | lemma | 625–643 | — | — | ⬜ | *not described yet* |
| 35 | [`IsLatticeOfRank.map_of_unitary`](35-IsLatticeOfRank.map_of_unitary.md) | lemma | 646–653 | — | — | ⬜ | *not described yet* |
| 36 | [`saturatedLattice`](36-saturatedLattice.md) | def | 656–664 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `saturatedLattice_le`, `isLatticeOfRank_saturatedLattice`, `discriminant_saturatedLattice`](37-saturatedLattice_le-and-2-more.md) | theorems | 667–687 | — | — | ⬜ | *not described yet* |
| 38 | [`one_le_sublatticeDiscriminant`](38-one_le_sublatticeDiscriminant.md) | lemma | 690–709 | — | — | ⬜ | *not described yet* |
| 39 | [`IsLatticeOfRank.exists_eq_colLattice_sublatticeBasis_mul`](39-IsLatticeOfRank.exists_eq_colLattice_sublatticeBasis_mul.md) | lemma | 712–757 | — | — | ⬜ | *not described yet* |
| 40 | [`isPrincipal_of_cardQuot_ne_zero`](40-isPrincipal_of_cardQuot_ne_zero.md) | lemma | 760–770 | — | — | ⬜ | *not described yet* |
| 41 | [`tsum_submoduleIndex_colLattice_inv_pow_le`](41-tsum_submoduleIndex_colLattice_inv_pow_le.md) | lemma | 773–784 | — | — | ⬜ | *not described yet* |
| 42 | [`IsLatticeOfRank.tsum_submoduleIndex_inv_pow_le`](42-IsLatticeOfRank.tsum_submoduleIndex_inv_pow_le.md) | theorem | 787–802 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/Mass.lean`](../../../../Lib/SiegelWeil/Mass.lean/README.md) · [`src/New/Spanning/RemainingTerms/SiegelLemma.lean`](../SiegelLemma.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Data.lean`](../Data.lean/README.md) · [`src/New/Spanning/RemainingTerms/LinkLattice.lean`](../LinkLattice.lean/README.md)
<!-- /frag:index -->
