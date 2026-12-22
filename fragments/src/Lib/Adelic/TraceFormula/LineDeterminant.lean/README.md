<!-- frag:readme file src/Lib/Adelic/TraceFormula/LineDeterminant.lean -->
# `src/Lib/Adelic/TraceFormula/LineDeterminant.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 402 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [LineDeterminant.lean](../../../../../../src/Lib/Adelic/TraceFormula/LineDeterminant.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–29 | — | — | ⬜ | *not described yet* |
| 2 | [`restrictGenEigenspace`](02-restrictGenEigenspace.md) | abbrev | 32–35 | — | — | ⬜ | *not described yet* |
| 3 | [`restrictGenEigenspace_pow`](03-restrictGenEigenspace_pow.md) | lemma | 38–41 | — | — | ⬜ | *not described yet* |
| 4 | [`trace_restrictGenEigenspace_mul`](04-trace_restrictGenEigenspace_mul.md) | lemma | 44–57 | — | — | ⬜ | *not described yet* |
| 5 | [`trace_restrictGenEigenspace_pow_mul`](05-trace_restrictGenEigenspace_pow_mul.md) | lemma | 60–71 | — | — | ⬜ | *not described yet* |
| 6 | [`trace_pow_mul_eq_sum`](06-trace_pow_mul_eq_sum.md) | lemma | 74–97 | — | — | ⬜ | *not described yet* |
| 7 | [`eq_of_sum_pow_mul_eq`](07-eq_of_sum_pow_mul_eq.md) | lemma | 100–110 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_finset_maxGenEigenspace_eq_bot`](08-exists_finset_maxGenEigenspace_eq_bot.md) | lemma | 113–124 | — | — | ⬜ | *not described yet* |
| 9 | [`trace_restrictGenEigenspace_eq`](09-trace_restrictGenEigenspace_eq.md) | lemma | 127–138 | — | — | ⬜ | *not described yet* |
| 10 | [`trace_restrictGenEigenspace_eq_of_ne_zero`](10-trace_restrictGenEigenspace_eq_of_ne_zero.md) | lemma | 141–152 | — | — | ⬜ | *not described yet* |
| 11 | [`trace_restrictGenEigenspace_one`](11-trace_restrictGenEigenspace_one.md) | lemma | 155–159 | — | — | ⬜ | *not described yet* |
| 12 | [`charpoly_eq_of_finrank_maxGenEigenspace_eq`](12-charpoly_eq_of_finrank_maxGenEigenspace_eq.md) | lemma | 162–171 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `charpoly_eq_of_trace_pow_eq`, `finrank_maxGenEigenspace_zero_of_det_ne_zero`](13-charpoly_eq_of_trace_pow_eq-and-1-more.md) | theorems | 174–187 | — | — | ⬜ | *not described yet* |
| 14 | [`charpoly_eq_of_trace_pow_succ_eq`](14-charpoly_eq_of_trace_pow_succ_eq.md) | lemma | 190–199 | — | — | ⬜ | *not described yet* |
| 15 | [`det_one_add_smul_of_isIdempotentElem`](15-det_one_add_smul_of_isIdempotentElem.md) | lemma | 202–219 | — | — | ⬜ | *not described yet* |
| 16 | [`LineRelation`](16-LineRelation.md) | structure | 222–245 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `mean_eq`, `commute_mean`, `mapsTo_mean`](17-mean_eq-and-2-more.md) | theorems | 248–270 | — | — | ⬜ | *not described yet* |
| 18 | [`restrict`](18-restrict.md) | lemma | 273–290 | — | — | ⬜ | *not described yet* |
| 19 | [`restrict_maxGenEigenspace`](19-restrict_maxGenEigenspace.md) | lemma | 293–302 | — | — | ⬜ | *not described yet* |
| 20 | [`norm_det_sq`](20-norm_det_sq.md) | lemma | 305–321 | — | — | ⬜ | *not described yet* |
| 21 | [`det_ne_zero`](21-det_ne_zero.md) | lemma | 324–329 | — | — | ⬜ | *not described yet* |
| 22 | [`finrank_range_eq_of_charpoly_eq`](22-finrank_range_eq_of_charpoly_eq.md) | lemma | 332–347 | — | — | ⬜ | *not described yet* |
| 23 | [`finrank_range_restrictGenEigenspace_eq`](23-finrank_range_restrictGenEigenspace_eq.md) | lemma | 350–372 | — | — | ⬜ | *not described yet* |
| 24 | [`trace_mul_mean_eq`](24-trace_mul_mean_eq.md) | theorem | 375–402 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Base.lean`](../../../Base.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/LevelCut.lean`](../LevelCut.lean/README.md)
<!-- /frag:index -->
