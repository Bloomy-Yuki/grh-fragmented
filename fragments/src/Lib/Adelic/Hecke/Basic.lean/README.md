<!-- frag:readme file src/Lib/Adelic/Hecke/Basic.lean -->
# `src/Lib/Adelic/Hecke/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 465 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [Basic.lean](../../../../../../src/Lib/Adelic/Hecke/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance : CoeFun (Rep A G) (G → Module.End A ·)`, `rightRegular`, `levelSpace`, `heckeFun`, `heckeCoset`, `classAut`, `DoubleCosets`](02-instance-CoeFun-Rep-A-G-G-Module.End-A-and-6-more.md) | definitions | 52–92 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `mem_levelSpace`, `map_mem_levelSpace_of_commute`, `mem_classAut`](03-mem_levelSpace-and-2-more.md) | theorems | 95–112 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_eq_map_mul_rep_mul`](04-exists_eq_map_mul_rep_mul.md) | lemma | 115–125 | — | — | ⬜ | *not described yet* |
| 5 | [`eq_and_eq_one_of_doubleCoset_rep`](05-eq_and_eq_one_of_doubleCoset_rep.md) | lemma | 128–141 | — | — | ⬜ | *not described yet* |
| 6 | [`classSum`](06-classSum.md) | def | 144–148 | — | — | ⬜ | *not described yet* |
| 7 | [`card_classAut_mul_mul`](07-card_classAut_mul_mul.md) | lemma | 151–162 | — | — | ⬜ | *not described yet* |
| 8 | [`classSum_eq_finsum_of_rep`](08-classSum_eq_finsum_of_rep.md) | lemma | 165–177 | — | — | ⬜ | *not described yet* |
| 9 | [`isLocallyConstant_of_eventually_mul`](09-isLocallyConstant_of_eventually_mul.md) | lemma | 180–193 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `finite_quotient_image_of_isCompact`, `_root_.IsCompact.relIndex_ne_zero`](10-finite_quotient_image_of_isCompact-and-1-more.md) | theorems | 196–211 | — | — | ⬜ | *not described yet* |
| 11 | [`relIndex_mul_measure_inf`](11-relIndex_mul_measure_inf.md) | lemma | 214–232 | — | — | ⬜ | *not described yet* |
| 12 | [`measure_inter_eq_inv_relIndex`](12-measure_inter_eq_inv_relIndex.md) | lemma | 235–244 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `HasFiniteCosets`, `IsHeckeFunction`](13-HasFiniteCosets-and-1-more.md) | definitions | 247–271 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `heckeFun_eq_sum_toFinset`, `map_heckeFun`, `levelSpace_anti`](14-heckeFun_eq_sum_toFinset-and-2-more.md) | theorems | 274–292 | — | — | ⬜ | *not described yet* |
| 15 | [`isHeckeFunction_doubleCoset`](15-isHeckeFunction_doubleCoset.md) | lemma | 295–311 | — | — | ⬜ | *not described yet* |
| 16 | [`heckeFun_eq_sum`](16-heckeFun_eq_sum.md) | lemma | 314–334 | — | — | ⬜ | *not described yet* |
| 17 | [`heckeFun_eq_sum_pullback`](17-heckeFun_eq_sum_pullback.md) | lemma | 337–360 | — | — | ⬜ | *not described yet* |
| 18 | [`heckeFun_comp`](18-heckeFun_comp.md) | lemma | 363–381 | — | — | ⬜ | *not described yet* |
| 19 | [`HasFiniteCosets.comp_inv_mul`](19-HasFiniteCosets.comp_inv_mul.md) | lemma | 384–394 | — | — | ⬜ | *not described yet* |
| 20 | [`heckeFun_comp_inv_mul`](20-heckeFun_comp_inv_mul.md) | lemma | 397–412 | — | — | ⬜ | *not described yet* |
| 21 | [`heckeFun_heckeFun`](21-heckeFun_heckeFun.md) | lemma | 415–432 | — | — | ⬜ | *not described yet* |
| 22 | [`heckeFun_mem_levelSpace`](22-heckeFun_mem_levelSpace.md) | lemma | 435–450 | — | — | ⬜ | *not described yet* |
| 23 | [`IsHeckeFunction.heckeFun_mem`](23-IsHeckeFunction.heckeFun_mem.md) | lemma | 453–465 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Base.lean`](../../../Base.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Hecke/ClassSums.lean`](../ClassSums.lean/README.md) · [`src/Lib/Adelic/TraceFormula/LevelAlgebra.lean`](../../TraceFormula/LevelAlgebra.lean/README.md) · [`src/Lib/Adelic/Unitary/Defs.lean`](../../Unitary/Defs.lean/README.md) · [`src/Lib/General/LinearAlgebra/IntegralLattices.lean`](../../../General/LinearAlgebra/IntegralLattices.lean/README.md) · [`src/Lib/General/Measure/HaarNormalisation.lean`](../../../General/Measure/HaarNormalisation.lean/README.md)
<!-- /frag:index -->
