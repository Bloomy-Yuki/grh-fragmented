<!-- frag:readme file src/Lib/PadicHodge/Kisin/PeriodMatrixBasis.lean -->
# `src/Lib/PadicHodge/Kisin/PeriodMatrixBasis.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1101 · **Fragments:** 40 · **Reviewed:** 0/40 · **Source:** [PeriodMatrixBasis.lean](../../../../../../src/Lib/PadicHodge/Kisin/PeriodMatrixBasis.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`tau_ne_zero`](02-tau_ne_zero.md) | lemma | 65–66 | — | — | ⬜ | *not described yet* |
| 3 | [`isUnit_geom_sum`](03-isUnit_geom_sum.md) | lemma | 69–81 | — | — | ⬜ | *not described yet* |
| 4 | [`lifting_the_exponent`](04-lifting_the_exponent.md) | lemma | 84–110 | — | — | ⬜ | *not described yet* |
| 5 | [`tau_pow_dvd_of_frobEnd_tau_pow_dvd`](05-tau_pow_dvd_of_frobEnd_tau_pow_dvd.md) | lemma | 113–128 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `associated_E_mul_tau_mu`, `associated_smul_E`](06-associated_E_mul_tau_mu-and-1-more.md) | theorems | 131–142 | — | — | ⬜ | *not described yet* |
| 7 | [`associated_teichmuller_pow_p_pow_sub_one`](07-associated_teichmuller_pow_p_pow_sub_one.md) | lemma | 145–165 | — | — | ⬜ | *not described yet* |
| 8 | [`associated_teichmuller_pow_sub_one`](08-associated_teichmuller_pow_sub_one.md) | lemma | 168–188 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_tau_mul_E_eq_mul_epsTilt_pow_sub_one`](09-exists_tau_mul_E_eq_mul_epsTilt_pow_sub_one.md) | lemma | 191–210 | — | — | ⬜ | *not described yet* |
| 10 | [`IsPeriodMatrix`](10-IsPeriodMatrix.md) | structure | 213–231 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `E_ne_zero`, `E_ne_zero'`](11-E_ne_zero-and-1-more.md) | theorems | 234–239 | — | — | ⬜ | *not described yet* |
| 12 | [`frobEnd_extendToBPlus_eq_extendToBPlus_frobEnd_of_comm`](12-frobEnd_extendToBPlus_eq_extendToBPlus_frobEnd_of_comm.md) | lemma | 242–255 | — | — | ⬜ | *not described yet* |
| 13 | [`frobeniusConj`](13-frobeniusConj.md) | def | 258–269 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_p_pow_mul_mem_amaxImage`](14-exists_p_pow_mul_mem_amaxImage.md) | lemma | 272–290 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_mulVec_eq_smul_of_frobEnd`](15-exists_mulVec_eq_smul_of_frobEnd.md) | lemma | 293–318 | — | — | ⬜ | *not described yet* |
| 16 | [`rank_le_card_of_sum_smul_eq_zero_iff`](16-rank_le_card_of_sum_smul_eq_zero_iff.md) | lemma | 321–343 | — | — | ⬜ | *not described yet* |
| 17 | [`IsPeriodBasis`](17-IsPeriodBasis.md) | structure | 346–363 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `mulVec_injective`, `exists_mulVec_mulVec_eq_smul`](18-mulVec_injective-and-1-more.md) | theorems | 366–383 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_pow_mul_mem_amaxImage`](19-exists_pow_mul_mem_amaxImage.md) | lemma | 386–413 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_frobenius_preimage`](20-exists_frobenius_preimage.md) | lemma | 416–473 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_ainfToBPlus_eq_pow_mul`](21-exists_ainfToBPlus_eq_pow_mul.md) | lemma | 476–507 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_spanning_matrix`](22-exists_spanning_matrix.md) | lemma | 510–580 | — | — | ⬜ | *not described yet* |
| 23 | [`dvd_dotProduct_of_dvd_dotProduct_pow_smul`](23-dvd_dotProduct_of_dvd_dotProduct_pow_smul.md) | lemma | 583–588 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_dotProduct_pow_smul_sub_mul_mem_span_pow`](24-exists_dotProduct_pow_smul_sub_mul_mem_span_pow.md) | lemma | 591–661 | — | — | ⬜ | *not described yet* |
| 25 | [`dvd_dotProduct_of_spanning`](25-dvd_dotProduct_of_spanning.md) | lemma | 664–680 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_basis`](26-exists_basis.md) | lemma | 683–717 | — | — | ⬜ | *not described yet* |
| 27 | [`_root_.New.Period.HasInvariantColumns`](27-_root_.New.Period.HasInvariantColumns.md) | def | 720–742 | — | — | ⬜ | *not described yet* |
| 28 | [`IsPeriodMatrixOf`](28-IsPeriodMatrixOf.md) | structure | 745–757 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `_root_.New.Period.matrixAction`, `_root_.New.Period.frobTwist`](29-_root_.New.Period.matrixAction-and-1-more.md) | definitions | 760–769 | — | — | ⬜ | *not described yet* |
| 30 | [`_root_.New.Period.IsCrystalline.exists_hasInvariantColumns`](30-_root_.New.Period.IsCrystalline.exists_hasInvariantColumns.md) | lemma | 772–785 | — | — | ⬜ | *not described yet* |
| 31 | [`_root_.New.Period.HasInvariantColumns.frobTwist`](31-_root_.New.Period.HasInvariantColumns.frobTwist.md) | lemma | 788–801 | — | — | ⬜ | *not described yet* |
| 32 | [`_root_.New.Period.HasInvariantColumns.exists_hodge_frame`](32-_root_.New.Period.HasInvariantColumns.exists_hodge_frame.md) | lemma | 804–821 | — | — | ⬜ | *not described yet* |
| 33 | [`_root_.New.Period.HasInvariantColumns.jump_ne_zero`](33-_root_.New.Period.HasInvariantColumns.jump_ne_zero.md) | lemma | 824–833 | — | — | ⬜ | *not described yet* |
| 34 | [`_root_.New.Period.mem_hodgeFil_of_mul_eq_hodgeMatrix`](34-_root_.New.Period.mem_hodgeFil_of_mul_eq_hodgeMatrix.md) | lemma | 836–844 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_map_eq_pow_smul`](35-exists_map_eq_pow_smul.md) | lemma | 847–856 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_map_eq_pow_smul_of_hasInvariantColumns`](36-exists_map_eq_pow_smul_of_hasInvariantColumns.md) | lemma | 859–882 | — | — | ⬜ | *not described yet* |
| 37 | [`IsChartOf.exists_mem_bicommutant_of_fixed`](37-IsChartOf.exists_mem_bicommutant_of_fixed.md) | lemma | 885–899 | — | — | ⬜ | *not described yet* |
| 38 | [`IsChartOf.exists_transition_matrix`](38-IsChartOf.exists_transition_matrix.md) | lemma | 902–923 | — | — | ⬜ | *not described yet* |
| 39 | [`IsChartOf.exists_mulVec_extendToBPlus_eq_smul`](39-IsChartOf.exists_mulVec_extendToBPlus_eq_smul.md) | lemma | 926–1008 | — | — | ⬜ | *not described yet* |
| 40 | [`IsChartOf.exists_isPeriodMatrixOf`](40-IsChartOf.exists_isPeriodMatrixOf.md) | lemma | 1011–1101 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Crystalline/HodgeTateJumps.lean`](../../Crystalline/HodgeTateJumps.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/Regularity.lean`](../../Crystalline/Regularity.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/Kisin/KummerChartDeRham.lean`](../KummerChartDeRham.lean/README.md) · [`src/Lib/PadicHodge/Kisin/PeriodMatrixFrame.lean`](../PeriodMatrixFrame.lean/README.md) · [`src/Lib/PadicHodge/RadiusLemma.lean`](../../RadiusLemma.lean/README.md)
<!-- /frag:index -->
