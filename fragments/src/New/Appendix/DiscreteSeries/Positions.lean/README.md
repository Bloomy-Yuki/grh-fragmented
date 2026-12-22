<!-- frag:readme file src/New/Appendix/DiscreteSeries/Positions.lean -->
# `src/New/Appendix/DiscreteSeries/Positions.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 529 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [Positions.lean](../../../../../../src/New/Appendix/DiscreteSeries/Positions.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–30 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `formAdjoint`, `initCols`](02-formAdjoint-and-1-more.md) | definitions | 33–40 | — | — | ⬜ | *not described yet* |
| 3 | [`IsPosition`](03-IsPosition.md) | structure | 43–62 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `LowersFlag`, `InducesOn`](04-LowersFlag-and-1-more.md) | definitions | 65–78 | — | — | ⬜ | *not described yet* |
| 5 | [`IsStationary`](05-IsStationary.md) | structure | 81–93 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `formAdjoint_mul`, `formAdjoint_sub`, `formAdjoint_formAdjoint`, `trace_formAdjoint`, `formAdjoint_intDiagonal`, `formAdjoint_one`, `formAdjoint_val`, `formAdjoint_sub_one`, `isometry_of_formAdjoint_mul_self`](06-formAdjoint_mul-and-8-more.md) | theorems | 96–149 | — | — | ⬜ | *not described yet* |
| 7 | [`formAdjoint_inclMatrix`](07-formAdjoint_inclMatrix.md) | lemma | 152–161 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `formAdjoint_mul_self`, `formAdjoint_mul_vec`, `vec_orthogonal`, `initCols_orthogonal`, `orthogonal_initCols`, `initCols_isotropic`](08-formAdjoint_mul_self-and-5-more.md) | theorems | 164–195 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_mul_eq_zero_and_mul_eq_one`](09-exists_mul_eq_zero_and_mul_eq_one.md) | lemma | 198–209 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `exists_mul_eq_zero_and_mul_initCols_eq_one`, `hasLeftInv`](10-exists_mul_eq_zero_and_mul_initCols_eq_one-and-1-more.md) | theorems | 212–228 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_eq_of_orthogonal`](11-exists_eq_of_orthogonal.md) | lemma | 231–272 | — | — | ⬜ | *not described yet* |
| 12 | [`trace_mul_eq_of_mul_initCols_eq_zero`](12-trace_mul_eq_of_mul_initCols_eq_zero.md) | lemma | 275–308 | — | — | ⬜ | *not described yet* |
| 13 | [`trace_mul_eq_trace_add_sum_of_inducesOn`](13-trace_mul_eq_trace_add_sum_of_inducesOn.md) | lemma | 311–371 | — | — | ⬜ | *not described yet* |
| 14 | [`lowersFlag_unique`](14-lowersFlag_unique.md) | lemma | 374–390 | — | — | ⬜ | *not described yet* |
| 15 | [`LowersFlag.mul`](15-LowersFlag.mul.md) | lemma | 393–419 | — | — | ⬜ | *not described yet* |
| 16 | [`IsStationary.pow_mulVec_col_zero`](16-IsStationary.pow_mulVec_col_zero.md) | lemma | 422–432 | — | — | ⬜ | *not described yet* |
| 17 | [`IsStationary.gram_pow_mulVec`](17-IsStationary.gram_pow_mulVec.md) | lemma | 435–464 | — | — | ⬜ | *not described yet* |
| 18 | [`IsPosition.trace_eq`](18-IsPosition.trace_eq.md) | lemma | 467–488 | — | — | ⬜ | *not described yet* |
| 19 | [`IsStationary.phase_eq`](19-IsStationary.phase_eq.md) | lemma | 491–510 | — | — | ⬜ | *not described yet* |
| 20 | [`IsStationary.trace_eq_and_phase_eq`](20-IsStationary.trace_eq_and_phase_eq.md) | theorem | 513–529 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Witt/WittTheorem.lean`](../../../../Lib/Adelic/Witt/WittTheorem.lean/README.md) · [`src/New/Appendix/DiscreteSeries/SteepParameters.lean`](../SteepParameters.lean/README.md)

**Used by files:** [`src/New/Appendix/DiscreteSeries/StationaryPosition.lean`](../StationaryPosition.lean/README.md)
<!-- /frag:index -->
