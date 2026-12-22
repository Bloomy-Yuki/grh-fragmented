<!-- frag:readme file src/Lib/Adelic/TraceFormula/LevelCut.lean -->
# `src/Lib/Adelic/TraceFormula/LevelCut.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 423 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [LevelCut.lean](../../../../../../src/Lib/Adelic/TraceFormula/LevelCut.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–43 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `cutLevel`, `isLevel_cutLevel_lineStabilizer`](02-cutLevel-and-1-more.md) | definitions | 46–56 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `commute_offPlace_ofSplitPlace`, `ofSplitPlace_mem_of_maxCompactAt_le`](03-commute_offPlace_ofSplitPlace-and-1-more.md) | theorems | 59–71 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `offRep`, `localRep`](04-offRep-and-1-more.md) | definitions | 74–84 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `apply_eq_offRep_localRep`, `commute_offRep_localRep`, `commute_localRep_offRep`](05-apply_eq_offRep_localRep-and-2-more.md) | theorems | 87–103 | — | — | ⬜ | *not described yet* |
| 6 | [`asAlgebraHom_offRep_apply`](06-asAlgebraHom_offRep_apply.md) | lemma | 106–122 | — | — | ⬜ | *not described yet* |
| 7 | [`cutInclusion`](07-cutInclusion.md) | def | 125–130 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_levelSpace_cutLevel_iff`](08-mem_levelSpace_cutLevel_iff.md) | lemma | 133–150 | — | — | ⬜ | *not described yet* |
| 9 | [`mem_levelSpace_iff_offRep_localRep`](09-mem_levelSpace_iff_offRep_localRep.md) | lemma | 153–160 | — | — | ⬜ | *not described yet* |
| 10 | [`offAction`](10-offAction.md) | def | 163–174 | — | — | ⬜ | *not described yet* |
| 11 | [`localAction`](11-localAction.md) | def | 177–188 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `coe_offAction_apply`, `coe_localAction_apply`](12-coe_offAction_apply-and-1-more.md) | theorems | 191–205 | — | — | ⬜ | *not described yet* |
| 13 | [`commute_offAction_localAction`](13-commute_offAction_localAction.md) | lemma | 208–216 | — | — | ⬜ | *not described yet* |
| 14 | [`coe_offAction_mul_localAction_apply`](14-coe_offAction_mul_localAction_apply.md) | lemma | 219–231 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `raiseAt`, `lowerAt`](15-raiseAt-and-1-more.md) | definitions | 234–247 | — | — | ⬜ | *not described yet* |
| 16 | [`meanAt`](16-meanAt.md) | def | 250–259 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `coe_raiseAt_apply`, `coe_lowerAt_apply`, `coe_cutInclusion_apply`, `coe_cutInclusion_meanAt_apply`, `meanAt_comp_cutInclusion`](17-coe_raiseAt_apply-and-4-more.md) | theorems | 262–293 | — | — | ⬜ | *not described yet* |
| 18 | [`trace_offAction_mul_mean`](18-trace_offAction_mul_mean.md) | lemma | 296–317 | — | — | ⬜ | *not described yet* |
| 19 | [`coe_offAction_pow_mul_raiseAt_pow_apply`](19-coe_offAction_pow_mul_raiseAt_pow_apply.md) | lemma | 320–333 | — | — | ⬜ | *not described yet* |
| 20 | [`lineRelation_offAction`](20-lineRelation_offAction.md) | lemma | 336–373 | — | — | ⬜ | *not described yet* |
| 21 | [`trace_eq_of_trace_cutLevel_eq`](21-trace_eq_of_trace_cutLevel_eq.md) | theorem | 376–423 | — | — | ⬜ | *not described yet* |

**Uses files:** [LevelAlgebra.lean](../LevelAlgebra.lean/README.md) · [LineDeterminant.lean](../LineDeterminant.lean/README.md) · [LineStabiliser.lean](../LineStabiliser.lean/README.md) · [OffPlace.lean](../OffPlace.lean/README.md)

**Used by files:** [CuspidalComparison.lean](../CuspidalComparison.lean/README.md)
<!-- /frag:index -->
