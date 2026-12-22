<!-- frag:readme file src/New/UpperBound/Seesaw/Cut.lean -->
# `src/New/UpperBound/Seesaw/Cut.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 403 · **Fragments:** 18 · **Reviewed:** 0/18 · **Source:** [Cut.lean](../../../../../../src/New/UpperBound/Seesaw/Cut.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–34 | — | — | ⬜ | *not described yet* |
| 2 | [`lt_m_of_le`](02-lt_m_of_le.md) | lemma | 37–39 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_conj_pow_mem_stdLevel`](03-exists_conj_pow_mem_stdLevel.md) | lemma | 42–71 | — | — | ⬜ | *not described yet* |
| 4 | [`IsStageCut`](04-IsStageCut.md) | structure | 74–94 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_isStageCut`](05-exists_isStageCut.md) | lemma | 97–130 | — | — | ⬜ | *not described yet* |
| 6 | [`cutPoints`](06-cutPoints.md) | def | 133–139 | — | — | ⬜ | *not described yet* |
| 7 | [`isStageCut_cutPoints`](07-isStageCut_cutPoints.md) | lemma | 142–145 | — | — | ⬜ | *not described yet* |
| 8 | [`cutMultiplicity`](08-cutMultiplicity.md) | def | 148–154 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `mk_mem_cutPoints_zero`, `mem_localLevel_of_mem_cutPoints`, `exists_cutMultiplicity_dvd`, `inclXFin_gradingY_mem_besselFin`](09-mk_mem_cutPoints_zero-and-3-more.md) | theorems | 157–190 | — | — | ⬜ | *not described yet* |
| 10 | [`smul_mem_cutPoints_iff`](10-smul_mem_cutPoints_iff.md) | lemma | 193–212 | — | — | ⬜ | *not described yet* |
| 11 | [`cutMultiplicity_smul`](11-cutMultiplicity_smul.md) | lemma | 215–222 | — | — | ⬜ | *not described yet* |
| 12 | [`card_le_residueMatrixCount`](12-card_le_residueMatrixCount.md) | lemma | 225–257 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `cutSumAt`, `cutSum`](13-cutSumAt-and-1-more.md) | definitions | 260–276 | — | — | ⬜ | *not described yet* |
| 14 | [`map_cutSum`](14-map_cutSum.md) | lemma | 279–289 | — | — | ⬜ | *not described yet* |
| 15 | [`cutSumAt_smul`](15-cutSumAt_smul.md) | lemma | 292–312 | — | — | ⬜ | *not described yet* |
| 16 | [`cutSum_comp_smul`](16-cutSum_comp_smul.md) | lemma | 315–338 | — | — | ⬜ | *not described yet* |
| 17 | [`isAdmissibleCombination_cutSumAt`](17-isAdmissibleCombination_cutSumAt.md) | lemma | 341–376 | — | — | ⬜ | *not described yet* |
| 18 | [`isAdmissibleCombination_cutSum`](18-isAdmissibleCombination_cutSum.md) | lemma | 379–403 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Periods/LatticeBounds.lean`](../../../../Lib/Weil/Periods/LatticeBounds.lean/README.md) · [`src/New/UpperBound/Seesaw/IntegralAsCosetSum.lean`](../IntegralAsCosetSum.lean/README.md) · [`src/New/UpperBound/Seesaw/UnfoldingStages.lean`](../UnfoldingStages.lean/README.md)

**Used by files:** [`src/New/UpperBound/Seesaw/SeesawIdentity.lean`](../SeesawIdentity.lean/README.md)
<!-- /frag:index -->
