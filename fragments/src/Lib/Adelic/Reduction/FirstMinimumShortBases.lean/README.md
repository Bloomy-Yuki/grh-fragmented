<!-- frag:readme file src/Lib/Adelic/Reduction/FirstMinimumShortBases.lean -->
# `src/Lib/Adelic/Reduction/FirstMinimumShortBases.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1027 · **Fragments:** 42 · **Reviewed:** 0/42 · **Source:** [FirstMinimumShortBases.lean](../../../../../../src/Lib/Adelic/Reduction/FirstMinimumShortBases.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–71 | — | — | ⬜ | *not described yet* |
| 2 | [`minkowski_pow_le_abs_det`](02-minkowski_pow_le_abs_det.md) | lemma | 74–104 | — | — | ⬜ | *not described yet* |
| 3 | [`span_eq_top_of_le_norm_dual`](03-span_eq_top_of_le_norm_dual.md) | lemma | 107–117 | — | — | ⬜ | *not described yet* |
| 4 | [`weak_transference`](04-weak_transference.md) | lemma | 120–160 | — | — | ⬜ | *not described yet* |
| 5 | [`weak_transference_covering_radius`](05-weak_transference_covering_radius.md) | lemma | 163–200 | — | — | ⬜ | *not described yet* |
| 6 | [`span_norm_le_eq_top_of_covering`](06-span_norm_le_eq_top_of_covering.md) | lemma | 203–226 | — | — | ⬜ | *not described yet* |
| 7 | [`dilationGroup`](07-dilationGroup.md) | def | 229–276 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `archCoords`, `latticeBall`, `firstMinimum`, `height`, `IsModerate`](08-archCoords-and-4-more.md) | definitions | 279–311 | — | — | ⬜ | *not described yet* |
| 9 | [`IsRapid`](09-IsRapid.md) | def | 314–322 | — | — | ⬜ | *not described yet* |
| 10 | [`stdForm_dotProduct_fst`](10-stdForm_dotProduct_fst.md) | lemma | 325–353 | — | — | ⬜ | *not described yet* |
| 11 | [`eq_zero_of_vecAtPoint_fst_eq_zero`](11-eq_zero_of_vecAtPoint_fst_eq_zero.md) | lemma | 356–365 | — | — | ⬜ | *not described yet* |
| 12 | [`vecAtPoint_move`](12-vecAtPoint_move.md) | lemma | 368–374 | — | — | ⬜ | *not described yet* |
| 13 | [`move_ratEmbed_mul_vecAtPoint_mulVec`](13-move_ratEmbed_mul_vecAtPoint_mulVec.md) | lemma | 377–388 | — | — | ⬜ | *not described yet* |
| 14 | [`baseLattice_move_ratEmbed_mul`](14-baseLattice_move_ratEmbed_mul.md) | lemma | 391–408 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `norm_archCoords_move_ratEmbed_mul_mulVec`, `exists_smul_mem_baseLattice`](15-norm_archCoords_move_ratEmbed_mul_mulVec-and-1-more.md) | theorems | 411–426 | — | — | ⬜ | *not described yet* |
| 16 | [`le_firstMinimum_iff`](16-le_firstMinimum_iff.md) | lemma | 429–440 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `firstMinimum_le`, `firstMinimum_le_one`](17-firstMinimum_le-and-1-more.md) | theorems | 443–449 | — | — | ⬜ | *not described yet* |
| 18 | [`mem_baseLattice_of_vecAtPoint_eq`](18-mem_baseLattice_of_vecAtPoint_eq.md) | lemma | 452–466 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_archCoords_le_of_vecAtPoint_eq`](19-norm_archCoords_le_of_vecAtPoint_eq.md) | lemma | 469–497 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_and_norm_le_of_vecAtPoint`](20-mem_and_norm_le_of_vecAtPoint.md) | lemma | 500–509 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_smul_mulVec_mem_latticeBall`](21-exists_smul_mulVec_mem_latticeBall.md) | lemma | 512–538 | — | — | ⬜ | *not described yet* |
| 22 | [`isIntegral_form`](22-isIntegral_form.md) | lemma | 541–553 | — | — | ⬜ | *not described yet* |
| 23 | [`coordsAt`](23-coordsAt.md) | def | 556–560 | — | — | ⬜ | *not described yet* |
| 24 | [`norm_coordsAt_le`](24-norm_coordsAt_le.md) | lemma | 563–571 | — | — | ⬜ | *not described yet* |
| 25 | [`norm_form_le`](25-norm_form_le.md) | lemma | 574–592 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_form_le_norm_archCoords_mul`](26-norm_form_le_norm_archCoords_mul.md) | lemma | 595–601 | — | — | ⬜ | *not described yet* |
| 27 | [`form_eq_zero_of_norm_mul_lt_one`](27-form_eq_zero_of_norm_mul_lt_one.md) | lemma | 604–611 | — | — | ⬜ | *not described yet* |
| 28 | [`eq_zero_of_isotropic_of_definite`](28-eq_zero_of_isotropic_of_definite.md) | lemma | 614–637 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `one_le_firstMinimum`, `firstMinimum_move_eq_one`](29-one_le_firstMinimum-and-1-more.md) | theorems | 640–660 | — | — | ⬜ | *not described yet* |
| 30 | [`finite_latticeBall`](30-finite_latticeBall.md) | lemma | 663–675 | — | — | ⬜ | *not described yet* |
| 31 | [`norm_archCoords_pos`](31-norm_archCoords_pos.md) | lemma | 678–682 | — | — | ⬜ | *not described yet* |
| 32 | [`firstMinimum_pos`](32-firstMinimum_pos.md) | lemma | 685–704 | — | — | ⬜ | *not described yet* |
| 33 | [`smul_mem_baseLattice_of_trace_int`](33-smul_mem_baseLattice_of_trace_int.md) | lemma | 707–764 | — | — | ⬜ | *not described yet* |
| 34 | [`inner_archCoords_two_div_smul`](34-inner_archCoords_two_div_smul.md) | lemma | 767–781 | — | — | ⬜ | *not described yet* |
| 35 | [`firstMinimum_le_norm_of_inner_int`](35-firstMinimum_le_norm_of_inner_int.md) | lemma | 784–843 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_norm_sub_archCoords_le`](36-exists_norm_sub_archCoords_le.md) | lemma | 846–868 | — | — | ⬜ | *not described yet* |
| 37 | [`span_eq_top_of_span_archCoords`](37-span_eq_top_of_span_archCoords.md) | lemma | 871–895 | — | — | ⬜ | *not described yet* |
| 38 | [`instance : NeZero (differentIdeal ℤ (𝓞 E)).absNorm`](38-instance-NeZero-differentIdeal-Z-O-E-.absNorm.md) | instance | 898–903 | — | — | ⬜ | *not described yet* |
| 39 | [`shortBasisConst`](39-shortBasisConst.md) | abbrev | 906–912 | — | — | ⬜ | *not described yet* |
| 40 | [`exists_short_basis`](40-exists_short_basis.md) | lemma | 915–951 | — | — | ⬜ | *not described yet* |
| 41 | [`exists_short_basis_stdSpace`](41-exists_short_basis_stdSpace.md) | lemma | 954–990 | — | — | ⬜ | *not described yet* |
| 42 | [`New.Rows.inf_le_firstMinimum_sum`](42-New.Rows.inf_le_firstMinimum_sum.md) | lemma | 993–1027 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/RationalPoints.lean`](../../Unitary/RationalPoints.lean/README.md) · [`src/Lib/General/NumberTheory/SUnitsAndClassNumber.lean`](../../../General/NumberTheory/SUnitsAndClassNumber.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Reduction/DefiniteClassSums.lean`](../DefiniteClassSums.lean/README.md) · [`src/Lib/Adelic/TraceFormula/IsotropicStabiliser.lean`](../../TraceFormula/IsotropicStabiliser.lean/README.md) · [`src/Lib/Adelic/TraceFormula/Stretch.lean`](../../TraceFormula/Stretch.lean/README.md) · [`src/Lib/DiscreteSeries/CuspKernel.lean`](../../../DiscreteSeries/CuspKernel.lean/README.md) · [`src/Lib/GaloisRep/Main/QuadraticStep.lean`](../../../GaloisRep/Main/QuadraticStep.lean/README.md) · [`src/Lib/Weil/DualPair/ShortIsotropicVectors.lean`](../../../Weil/DualPair/ShortIsotropicVectors.lean/README.md)
<!-- /frag:index -->
