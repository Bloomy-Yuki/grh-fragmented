<!-- frag:readme file src/Lib/PadicHodge/Limit/CrystallineLimit.lean -->
# `src/Lib/PadicHodge/Limit/CrystallineLimit.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 757 · **Fragments:** 18 · **Reviewed:** 0/18 · **Source:** [CrystallineLimit.lean](../../../../../../src/Lib/PadicHodge/Limit/CrystallineLimit.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`periodTensorMap_injective`](02-periodTensorMap_injective.md) | lemma | 62–67 | — | — | ⬜ | *not described yet* |
| 3 | [`IsCrystallineUpTo`](03-IsCrystallineUpTo.md) | def | 70–73 | — | — | ⬜ | *not described yet* |
| 4 | [`PadicRep`](04-PadicRep.md) | structure | 76–85 | — | — | ⬜ | *not described yet* |
| 5 | [`applyVec`](05-applyVec.md) | abbrev | 88–97 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Lift.uniform_period_bound`](06-New.Lift.uniform_period_bound.md) | lemma | 100–205 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `groupRingHom`, `viaGroupRing`](07-groupRingHom-and-1-more.md) | definitions | 208–241 | — | — | ⬜ | *not described yet* |
| 8 | [`IsFiniteGroupRingQuotient`](08-IsFiniteGroupRingQuotient.md) | structure | 244–266 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_finite_groupRing_quotient`](09-exists_finite_groupRing_quotient.md) | lemma | 269–331 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_pos_mem_pow_of_norm_trace_le`](10-exists_pos_mem_pow_of_norm_trace_le.md) | lemma | 334–376 | — | — | ⬜ | *not described yet* |
| 11 | [`linearIndependent_of_mem_fixedPeriods`](11-linearIndependent_of_mem_fixedPeriods.md) | lemma | 379–435 | — | — | ⬜ | *not described yet* |
| 12 | [`finite_free_of_fixed_periods`](12-finite_free_of_fixed_periods.md) | lemma | 438–475 | — | — | ⬜ | *not described yet* |
| 13 | [`separated_and_complete_of_free`](13-separated_and_complete_of_free.md) | lemma | 478–486 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `eq_zero_of_forall_mem_nsmulRange`, `exists_forall_sub_mem_nsmulRange_of_sub_mem`](14-eq_zero_of_forall_mem_nsmulRange-and-1-more.md) | theorems | 489–501 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_monotone_coord_support`](15-exists_monotone_coord_support.md) | lemma | 504–526 | — | — | ⬜ | *not described yet* |
| 16 | [`mem_span_of_forall_mem_span_preimage`](16-mem_span_of_forall_mem_span_preimage.md) | lemma | 529–606 | — | — | ⬜ | *not described yet* |
| 17 | [`baseChange_mem_nsmulRange_and_eq_zero_of_eq_zero`](17-baseChange_mem_nsmulRange_and_eq_zero_of_eq_zero.md) | lemma | 609–650 | — | — | ⬜ | *not described yet* |
| 18 | [`isCrystalline_of_trace_limit`](18-isCrystalline_of_trace_limit.md) | lemma | 653–757 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean`](../../../GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean/README.md) · [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../../General/NumberTheory/PadicLimitsValuation.lean/README.md) · [`src/Lib/PadicHodge/Kisin/PeriodMatrixFrame.lean`](../../Kisin/PeriodMatrixFrame.lean/README.md) · [`src/Lib/PadicHodge/RadiusLemma.lean`](../../RadiusLemma.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Avatar/HeckeBaseChange.lean`](../../../ClassField/Avatar/HeckeBaseChange.lean/README.md) · [`src/Lib/PadicHodge/Limit/TraceLimit.lean`](../TraceLimit.lean/README.md) · [`src/Lib/Shimura/Eigenspace.lean`](../../../Shimura/Eigenspace.lean/README.md)
<!-- /frag:index -->
