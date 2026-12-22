<!-- frag:readme file src/New/Appendix/DiscreteSeries/PositionGroup.lean -->
# `src/New/Appendix/DiscreteSeries/PositionGroup.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 794 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [PositionGroup.lean](../../../../../../src/New/Appendix/DiscreteSeries/PositionGroup.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `mul_initCols`, `mul_initCols_eq`](02-mul_initCols-and-1-more.md) | theorems | 45–58 | — | — | ⬜ | *not described yet* |
| 3 | [`LowersFlag.inv`](03-LowersFlag.inv.md) | lemma | 61–95 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `positionGroup`, `positionSum`](04-positionGroup-and-1-more.md) | definitions | 98–111 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `lowersFlag_positionSum`, `exists_sub_one_mul_eq_initCols_mul`, `positionSum_mul`](05-lowersFlag_positionSum-and-2-more.md) | theorems | 114–134 | — | — | ⬜ | *not described yet* |
| 6 | [`isClosed_positionGroup`](06-isClosed_positionGroup.md) | lemma | 137–155 | — | — | ⬜ | *not described yet* |
| 7 | [`vec_orthogonal_sub_one_mul`](07-vec_orthogonal_sub_one_mul.md) | lemma | 158–173 | — | — | ⬜ | *not described yet* |
| 8 | [`inducesOn`](08-inducesOn.md) | lemma | 176–209 | — | — | ⬜ | *not described yet* |
| 9 | [`formAdjoint_conj_mul`](09-formAdjoint_conj_mul.md) | lemma | 212–236 | — | — | ⬜ | *not described yet* |
| 10 | [`isometry_formAdjoint_conj`](10-isometry_formAdjoint_conj.md) | lemma | 239–248 | — | — | ⬜ | *not described yet* |
| 11 | [`inducedHom`](11-inducedHom.md) | def | 251–257 | — | — | ⬜ | *not described yet* |
| 12 | [`inducedHom_val`](12-inducedHom_val.md) | lemma | 260–261 | — | — | ⬜ | *not described yet* |
| 13 | [`inducedHom_eq`](13-inducedHom_eq.md) | lemma | 264–276 | — | — | ⬜ | *not described yet* |
| 14 | [`periodIntegrand`](14-periodIntegrand.md) | def | 279–287 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_inducedHom_eq`](15-exists_inducedHom_eq.md) | lemma | 290–322 | — | — | ⬜ | *not described yet* |
| 16 | [`IsStationary.isLaplaceDatum`](16-IsStationary.isLaplaceDatum.md) | theorem | 325–382 | — | — | ⬜ | *not described yet* |
| 17 | [`IsStationary.integrable_periodIntegrand_and_measure_le`](17-IsStationary.integrable_periodIntegrand_and_measure_le.md) | theorem | 385–433 | — | — | ⬜ | *not described yet* |
| 18 | [`IsStationary.period_lower_bound_of_surjective`](18-IsStationary.period_lower_bound_of_surjective.md) | theorem | 436–509 | — | — | ⬜ | *not described yet* |
| 19 | [`IsPosition.gram_fromCols`](19-IsPosition.gram_fromCols.md) | lemma | 512–540 | — | — | ⬜ | *not described yet* |
| 20 | [`conj_inl_sub_one`](20-conj_inl_sub_one.md) | lemma | 543–551 | — | — | ⬜ | *not described yet* |
| 21 | [`norm_conj_inl_le`](21-norm_conj_inl_le.md) | lemma | 554–571 | — | — | ⬜ | *not described yet* |
| 22 | [`conj_inl_sub_one_mul`](22-conj_inl_sub_one_mul.md) | lemma | 574–579 | — | — | ⬜ | *not described yet* |
| 23 | [`lowersFlag_conj_inl_sub_one`](23-lowersFlag_conj_inl_sub_one.md) | lemma | 582–604 | — | — | ⬜ | *not described yet* |
| 24 | [`inducesOn_conj_inl_sub_one`](24-inducesOn_conj_inl_sub_one.md) | lemma | 607–625 | — | — | ⬜ | *not described yet* |
| 25 | [`IsPosition.exists_conj_inl_eq`](25-IsPosition.exists_conj_inl_eq.md) | lemma | 628–653 | — | — | ⬜ | *not described yet* |
| 26 | [`IsSteep.lowestKType_neg_mem`](26-IsSteep.lowestKType_neg_mem.md) | lemma | 656–666 | — | — | ⬜ | *not described yet* |
| 27 | [`sq_norm_fromCols_le`](27-sq_norm_fromCols_le.md) | lemma | 669–680 | — | — | ⬜ | *not described yet* |
| 28 | [`IsSteep.exists_isStationary_conjTranspose_mul_mul_eq_one`](28-IsSteep.exists_isStationary_conjTranspose_mul_mul_eq_one.md) | lemma | 683–711 | — | — | ⬜ | *not described yet* |
| 29 | [`IsSteep.exists_volume_le_mul_norm_integral_dsCoeff`](29-IsSteep.exists_volume_le_mul_norm_integral_dsCoeff.md) | theorem | 714–794 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Appendix/DiscreteSeries/Periods.lean`](../Periods.lean/README.md) · [`src/New/Appendix/DiscreteSeries/StationaryPosition.lean`](../StationaryPosition.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/DeepLevelVanishing.lean`](../../../Determinant/AuxiliaryForms/DeepLevelVanishing.lean/README.md) · [`src/New/Spanning/Bessel/LargeFunction.lean`](../../../Spanning/Bessel/LargeFunction.lean/README.md)
<!-- /frag:index -->
