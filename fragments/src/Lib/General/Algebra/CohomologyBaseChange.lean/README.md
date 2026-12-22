<!-- frag:readme file src/Lib/General/Algebra/CohomologyBaseChange.lean -->
# `src/Lib/General/Algebra/CohomologyBaseChange.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 331 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [CohomologyBaseChange.lean](../../../../../../src/Lib/General/Algebra/CohomologyBaseChange.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`baseChangeMap_tmul`](02-baseChangeMap_tmul.md) | lemma | 62–67 | — | — | ⬜ | *not described yet* |
| 3 | [`Comparison.pullₗ`](03-Comparison.pulll.md) | def | 70–79 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `Comparison.pullₗ_apply`, `tensorWith.whiskerLeft_mk_comp_coeffHom`](04-Comparison.pulll_apply-and-1-more.md) | theorems | 82–95 | — | — | ⬜ | *not described yet* |
| 5 | [`baseChangeMap_pull`](05-baseChangeMap_pull.md) | lemma | 98–110 | — | — | ⬜ | *not described yet* |
| 6 | [`push_homReprEquiv_symm`](06-push_homReprEquiv_symm.md) | lemma | 113–124 | — | — | ⬜ | *not described yet* |
| 7 | [`HasBaseChange.yonedaEquiv₀`](07-HasBaseChange.yonedaEquiv0.md) | def | 127–135 | — | — | ⬜ | *not described yet* |
| 8 | [`HasBaseChange.yonedaEquiv₀_apply`](08-HasBaseChange.yonedaEquiv0_apply.md) | lemma | 138–141 | — | — | ⬜ | *not described yet* |
| 9 | [`HasBaseChange.baseChangeMap_bijective_freeAb_reprBy`](09-HasBaseChange.baseChangeMap_bijective_freeAb_reprBy.md) | lemma | 144–163 | — | — | ⬜ | *not described yet* |
| 10 | [`hasFlatBaseChange_freeAb_reprBy`](10-hasFlatBaseChange_freeAb_reprBy.md) | lemma | 166–169 | — | — | ⬜ | *not described yet* |
| 11 | [`HasBaseChange.precompₗ`](11-HasBaseChange.precompl.md) | def | 172–178 | — | — | ⬜ | *not described yet* |
| 12 | [`HasBaseChange.baseChangeMap_lTensor_precompₗ`](12-HasBaseChange.baseChangeMap_lTensor_precompl.md) | lemma | 181–189 | — | — | ⬜ | *not described yet* |
| 13 | [`HasBaseChange.tensoredSeq`](13-HasBaseChange.tensoredSeq.md) | def | 192–207 | — | — | ⬜ | *not described yet* |
| 14 | [`HasBaseChange.devissage`](14-HasBaseChange.devissage.md) | lemma | 210–230 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `IsAcyclicAt`, `CoeffCompBijective`](15-IsAcyclicAt-and-1-more.md) | definitions | 233–247 | — | — | ⬜ | *not described yet* |
| 16 | [`Comparison.IsBijective.baseChangeMap_bijective_iff`](16-Comparison.IsBijective.baseChangeMap_bijective_iff.md) | lemma | 250–270 | — | — | ⬜ | *not described yet* |
| 17 | [`algBaseChangeAdj`](17-algBaseChangeAdj.md) | def | 273–292 | — | — | ⬜ | *not described yet* |
| 18 | [`baseChangeTranspose`](18-baseChangeTranspose.md) | abbrev | 295–301 | — | — | ⬜ | *not described yet* |
| 19 | [`pointMap_algBaseChange_unit_bijective`](19-pointMap_algBaseChange_unit_bijective.md) | lemma | 304–316 | — | — | ⬜ | *not described yet* |
| 20 | [`New.Variety.powers_le_comap_powers`](20-New.Variety.powers_le_comap_powers.md) | lemma | 319–331 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/BijectiveComparisons.lean`](../../../Cohomology/Etale/BijectiveComparisons.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/TorsionTheories.lean`](../../../Cohomology/TorsionTheories.lean/README.md) · [`src/Lib/PadicComparison/Completion.lean`](../../../PadicComparison/Completion.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCovers.lean`](../../../PadicComparison/Descent/TestCovers.lean/README.md)
<!-- /frag:index -->
