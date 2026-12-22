<!-- frag:readme file src/Lib/Adelic/Reduction/FiniteVolume.lean -->
# `src/Lib/Adelic/Reduction/FiniteVolume.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 824 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [FiniteVolume.lean](../../../../../../src/Lib/Adelic/Reduction/FiniteVolume.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_mul_twoAtInfinity_pow_mul_eq_toAdele`](02-exists_mul_twoAtInfinity_pow_mul_eq_toAdele.md) | lemma | 66–83 | — | — | ⬜ | *not described yet* |
| 3 | [`isCompact_setOf_le_ideleAbs_det`](03-isCompact_setOf_le_ideleAbs_det.md) | lemma | 86–123 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_compact_gram_entry`](04-exists_compact_gram_entry.md) | lemma | 126–155 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_isCompact_profileBases`](05-exists_isCompact_profileBases.md) | lemma | 158–207 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `finitePartGL`, `formDual`, `projectionOff`, `formDualOff`](06-finitePartGL-and-3-more.md) | definitions | 210–244 | — | — | ⬜ | *not described yet* |
| 7 | [`IsBoundedDualBasis`](07-IsBoundedDualBasis.md) | structure | 247–260 | — | — | ⬜ | *not described yet* |
| 8 | [`star_frame_mul_gram_eq_star_dyadicDiag_inv_mul`](08-star_frame_mul_gram_eq_star_dyadicDiag_inv_mul.md) | lemma | 263–271 | — | — | ⬜ | *not described yet* |
| 9 | [`star_dyadicDiag_inv_mul_projectionOff`](09-star_dyadicDiag_inv_mul_projectionOff.md) | lemma | 274–287 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_isBoundedDualBasis`](10-exists_isBoundedDualBasis.md) | lemma | 290–365 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `instance : (volume : Measure (G E s)).IsHaarMeasure`, `instance : SFinite (volume : Measure (G E s))`](11-instance-volume-Measure-G-E-s-.IsHaarMeasure-and-1-more.md) | definitions | 368–392 | — | — | ⬜ | *not described yet* |
| 12 | [`Space.quotMeasure`](12-Space.quotMeasure.md) | abbrev | 395–404 | — | — | ⬜ | *not described yet* |
| 13 | [`Core.eq_of_add_smul_eq_of_hermitian`](13-Core.eq_of_add_smul_eq_of_hermitian.md) | lemma | 407–430 | — | — | ⬜ | *not described yet* |
| 14 | [`Core.encard_hermitian_le`](14-Core.encard_hermitian_le.md) | lemma | 433–466 | — | — | ⬜ | *not described yet* |
| 15 | [`Space.ideleAbs_det_x`](15-Space.ideleAbs_det_x.md) | lemma | 469–475 | — | — | ⬜ | *not described yet* |
| 16 | [`Core.unitBoxGL`](16-Core.unitBoxGL.md) | def | 478–482 | — | — | ⬜ | *not described yet* |
| 17 | [`Core.isCompact_unitBoxGL`](17-Core.isCompact_unitBoxGL.md) | lemma | 485–486 | — | — | ⬜ | *not described yet* |
| 18 | [`Core.two_pow_sq_le_encard_profileBases`](18-Core.two_pow_sq_le_encard_profileBases.md) | lemma | 489–538 | — | — | ⬜ | *not described yet* |
| 19 | [`Space.exists_isCompact_gram_entry_mem`](19-Space.exists_isCompact_gram_entry_mem.md) | lemma | 541–549 | — | — | ⬜ | *not described yet* |
| 20 | [`Space.exists_perm_natAbs_add_le`](20-Space.exists_perm_natAbs_add_le.md) | lemma | 552–576 | — | — | ⬜ | *not described yet* |
| 21 | [`Core.sum_toNat_neg_add_le`](21-Core.sum_toNat_neg_add_le.md) | lemma | 579–605 | — | — | ⬜ | *not described yet* |
| 22 | [`Space.encard_profileBases_mul_le_lintegral`](22-Space.encard_profileBases_mul_le_lintegral.md) | lemma | 608–651 | — | — | ⬜ | *not described yet* |
| 23 | [`Space.lintegral_ne_top_of_le_encard_profileBases`](23-Space.lintegral_ne_top_of_le_encard_profileBases.md) | lemma | 654–715 | — | — | ⬜ | *not described yet* |
| 24 | [`Space.exists_encard_le_of_mem_profileBases`](24-Space.exists_encard_le_of_mem_profileBases.md) | lemma | 718–744 | — | — | ⬜ | *not described yet* |
| 25 | [`Space.lintegral_encard_ne_top`](25-Space.lintegral_encard_ne_top.md) | lemma | 747–812 | — | — | ⬜ | *not described yet* |
| 26 | [`Space.isFiniteMeasure_quotMeasure`](26-Space.isFiniteMeasure_quotMeasure.md) | instance | 815–824 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Reduction/MinkowskiTheorems.lean`](../MinkowskiTheorems.lean/README.md) · [`src/Lib/Adelic/Unitary/WeakApproximation.lean`](../../Unitary/WeakApproximation.lean/README.md) · [`src/Lib/General/NumberTheory/SUnitsAndClassNumber.lean`](../../../General/NumberTheory/SUnitsAndClassNumber.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Reduction/DefiniteClassSums.lean`](../DefiniteClassSums.lean/README.md) · [`src/Lib/Shimura/TraceFormula/DefiniteTrace.lean`](../../../Shimura/TraceFormula/DefiniteTrace.lean/README.md)
<!-- /frag:index -->
