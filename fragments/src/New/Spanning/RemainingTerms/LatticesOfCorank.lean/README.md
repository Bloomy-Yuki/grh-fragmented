<!-- frag:readme file src/New/Spanning/RemainingTerms/LatticesOfCorank.lean -->
# `src/New/Spanning/RemainingTerms/LatticesOfCorank.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 880 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [LatticesOfCorank.lean](../../../../../../src/New/Spanning/RemainingTerms/LatticesOfCorank.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–35 | — | — | ⬜ | *not described yet* |
| 2 | [`sum_classes_le_of_sum_translates_le`](02-sum_classes_le_of_sum_translates_le.md) | lemma | 38–87 | — | — | ⬜ | *not described yet* |
| 3 | [`InverseRowsCongruent`](03-InverseRowsCongruent.md) | abbrev | 90–97 | — | — | ⬜ | *not described yet* |
| 4 | [`inv_mul_mem_of_inverseRowsCongruent`](04-inv_mul_mem_of_inverseRowsCongruent.md) | lemma | 100–121 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `BoundedDiscSublattice`, `unimodularLattice`](05-BoundedDiscSublattice-and-1-more.md) | definitions | 124–151 | — | — | ⬜ | *not described yet* |
| 6 | [`RowVanishesModPiN`](06-RowVanishesModPiN.md) | def | 154–160 | — | — | ⬜ | *not described yet* |
| 7 | [`discWeightIfRowVanishes`](07-discWeightIfRowVanishes.md) | def | 163–169 | — | — | ⬜ | *not described yet* |
| 8 | [`LatticeStabilizerCoset`](08-LatticeStabilizerCoset.md) | abbrev | 172–177 | — | — | ⬜ | *not described yet* |
| 9 | [`map_le_and_rowVanishesModPiN_of_out_eq`](09-map_le_and_rowVanishesModPiN_of_out_eq.md) | lemma | 180–217 | — | — | ⬜ | *not described yet* |
| 10 | [`tsum_discriminant_inv_le_of_out_eq`](10-tsum_discriminant_inv_le_of_out_eq.md) | lemma | 220–257 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_mk_out_eq_embFin_mul`](11-exists_mk_out_eq_embFin_mul.md) | lemma | 260–280 | — | — | ⬜ | *not described yet* |
| 12 | [`genIndex_piN_eq_pow`](12-genIndex_piN_eq_pow.md) | lemma | 283–291 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_smul_intVectors_iff`](13-mem_smul_intVectors_iff.md) | lemma | 294–300 | — | — | ⬜ | *not described yet* |
| 14 | [`sub_mem_smul_intVectors_of_values`](14-sub_mem_smul_intVectors_of_values.md) | lemma | 303–333 | — | — | ⬜ | *not described yet* |
| 15 | [`encard_le_of_vecMul_mem_smul`](15-encard_le_of_vecMul_mem_smul.md) | lemma | 336–386 | — | — | ⬜ | *not described yet* |
| 16 | [`encard_rowVanishesModPiN_le`](16-encard_rowVanishesModPiN_le.md) | lemma | 389–432 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_saturatedLattice_encard_rowVanishesModPiN_le`](17-exists_saturatedLattice_encard_rowVanishesModPiN_le.md) | lemma | 435–476 | — | — | ⬜ | *not described yet* |
| 18 | [`mul_inv_pow_le_of_mul_le`](18-mul_inv_pow_le_of_mul_le.md) | lemma | 479–495 | — | — | ⬜ | *not described yet* |
| 19 | [`one_le_sublatticeDiscriminant_unimodular`](19-one_le_sublatticeDiscriminant_unimodular.md) | lemma | 498–510 | — | — | ⬜ | *not described yet* |
| 20 | [`subspaceDiscWeight`](20-subspaceDiscWeight.md) | abbrev | 513–517 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_discWeightIfRowVanishes_eq_encard_mul`](21-sum_discWeightIfRowVanishes_eq_encard_mul.md) | lemma | 520–535 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_sum_discWeightIfRowVanishes_le`](22-exists_sum_discWeightIfRowVanishes_le.md) | lemma | 538–599 | — | — | ⬜ | *not described yet* |
| 23 | [`tsum_index_saturatedLattice_le`](23-tsum_index_saturatedLattice_le.md) | lemma | 602–622 | — | — | ⬜ | *not described yet* |
| 24 | [`sum_tsum_discWeightIfRowVanishes_le`](24-sum_tsum_discWeightIfRowVanishes_le.md) | lemma | 625–696 | — | — | ⬜ | *not described yet* |
| 25 | [`tailScale_nonneg`](25-tailScale_nonneg.md) | lemma | 699–707 | — | — | ⬜ | *not described yet* |
| 26 | [`add_mul_succ_pow_three_le`](26-add_mul_succ_pow_three_le.md) | lemma | 710–722 | — | — | ⬜ | *not described yet* |
| 27 | [`pow_mul_discriminantBound_pow_le`](27-pow_mul_discriminantBound_pow_le.md) | lemma | 725–748 | — | — | ⬜ | *not described yet* |
| 28 | [`pow_mul_mul_rootDiscr_pow_le_tailScale`](28-pow_mul_mul_rootDiscr_pow_le_tailScale.md) | lemma | 751–782 | — | — | ⬜ | *not described yet* |
| 29 | [`mul_rootDiscr_pow_le_tailScale_pow_div`](29-mul_rootDiscr_pow_le_tailScale_pow_div.md) | lemma | 785–813 | — | — | ⬜ | *not described yet* |
| 30 | [`sum_discriminant_inv_le`](30-sum_discriminant_inv_le.md) | theorem | 816–880 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/RemainingTerms/FramesOverLattice.lean`](../FramesOverLattice.lean/README.md) · [`src/New/Spanning/Unfolding/Climbing.lean`](../../Unfolding/Climbing.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Count.lean`](../Count.lean/README.md)
<!-- /frag:index -->
