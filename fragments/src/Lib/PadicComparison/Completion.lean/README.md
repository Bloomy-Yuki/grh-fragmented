<!-- frag:readme file src/Lib/PadicComparison/Completion.lean -->
# `src/Lib/PadicComparison/Completion.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 560 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [Completion.lean](../../../../../src/Lib/PadicComparison/Completion.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`IsDerivedComplete`](02-IsDerivedComplete.md) | abbrev | 67–72 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `IsDerivedComplete.of_isAdicComplete`, `IsDerivedComplete.exists_apply_eq_of_approx`, `IsDerivedComplete.pi`](03-IsDerivedComplete.of_isAdicComplete-and-2-more.md) | theorems | 75–94 | — | — | ⬜ | *not described yet* |
| 4 | [`IsDerivedComplete.of_retract`](04-IsDerivedComplete.of_retract.md) | lemma | 97–118 | — | — | ⬜ | *not described yet* |
| 5 | [`IsDerivedComplete.congr`](05-IsDerivedComplete.congr.md) | lemma | 121–123 | — | — | ⬜ | *not described yet* |
| 6 | [`partialSums`](06-partialSums.md) | def | 126–130 | — | — | ⬜ | *not described yet* |
| 7 | [`IsDerivedComplete.baseChange`](07-IsDerivedComplete.baseChange.md) | lemma | 133–196 | — | — | ⬜ | *not described yet* |
| 8 | [`IsDerivedComplete.cohomology`](08-IsDerivedComplete.cohomology.md) | lemma | 199–222 | — | — | ⬜ | *not described yet* |
| 9 | [`ModShortExact`](09-ModShortExact.md) | abbrev | 225–230 | — | — | ⬜ | *not described yet* |
| 10 | [`modShortExact_of_isSMulRegular_of_isReductionMod`](10-modShortExact_of_isSMulRegular_of_isReductionMod.md) | lemma | 233–252 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `modShortExact_of_isReductionMod`, `ModShortExact.exists_smul_eq_of_push_eq_zero`](11-modShortExact_of_isReductionMod-and-1-more.md) | theorems | 255–268 | — | — | ⬜ | *not described yet* |
| 12 | [`IsSMulDivisible`](12-IsSMulDivisible.md) | def | 271–273 | — | — | ⬜ | *not described yet* |
| 13 | [`IsDerivedComplete.eq_zero_of_mem_of_isSMulDivisible`](13-IsDerivedComplete.eq_zero_of_mem_of_isSMulDivisible.md) | lemma | 276–285 | — | — | ⬜ | *not described yet* |
| 14 | [`Comparison.IsBijective.of_mod`](14-Comparison.IsBijective.of_mod.md) | lemma | 288–346 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `IsCompleteTorsionFree.isDerivedComplete`, `IsCompleteTorsionFree.isSMulRegular_natCast`](15-IsCompleteTorsionFree.isDerivedComplete-and-1-more.md) | theorems | 349–360 | — | — | ⬜ | *not described yet* |
| 16 | [`IsCompletionBijective`](16-IsCompletionBijective.md) | abbrev | 363–367 | — | — | ⬜ | *not described yet* |
| 17 | [`IsCompletionBijective.of_dvd_sub_of_pow_dvd`](17-IsCompletionBijective.of_dvd_sub_of_pow_dvd.md) | lemma | 370–387 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `exists_dvd_sub_algebraMap`, `isCompletionBijective_completion`](18-exists_dvd_sub_algebraMap-and-1-more.md) | theorems | 390–403 | — | — | ⬜ | *not described yet* |
| 19 | [`IsCompletionBijective.linearMap_comp_bijective`](19-IsCompletionBijective.linearMap_comp_bijective.md) | lemma | 406–422 | — | — | ⬜ | *not described yet* |
| 20 | [`IsReductionMod.comp_algebraMap`](20-IsReductionMod.comp_algebraMap.md) | lemma | 425–440 | — | — | ⬜ | *not described yet* |
| 21 | [`HasFlatBaseChange.isBijective_of_isReductionMod`](21-HasFlatBaseChange.isBijective_of_isReductionMod.md) | lemma | 443–491 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `algCompletion.of`, `moduleCompletion`, `instance : (moduleCompletion S p).Additive`](22-algCompletion.of-and-2-more.md) | definitions | 494–512 | — | — | ⬜ | *not described yet* |
| 23 | [`moduleCompletionIso`](23-moduleCompletionIso.md) | def | 515–530 | — | — | ⬜ | *not described yet* |
| 24 | [`New.Variety.Comparison.coeffCompBijective_id_iff_restrict`](24-New.Variety.Comparison.coeffCompBijective_id_iff_restrict.md) | lemma | 533–560 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/CohomologyBaseChange.lean`](../../General/Algebra/CohomologyBaseChange.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Etale/EllAdicCohomology.lean`](../../Cohomology/Etale/EllAdicCohomology.lean/README.md) · [`src/Lib/PadicComparison/Crystalline/DividedPowerEnvelope.lean`](../Crystalline/DividedPowerEnvelope.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/GenericFibre.lean`](../HodgeTate/GenericFibre.lean/README.md)
<!-- /frag:index -->
