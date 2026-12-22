<!-- frag:readme file src/Lib/DiscreteSeries/Haar/GramCoordinates.lean -->
# `src/Lib/DiscreteSeries/Haar/GramCoordinates.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 497 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [GramCoordinates.lean](../../../../../../src/Lib/DiscreteSeries/Haar/GramCoordinates.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–34 | — | — | ⬜ | *not described yet* |
| 2 | [`joinCols`](02-joinCols.md) | def | 37–47 | — | — | ⬜ | *not described yet* |
| 3 | [`continuous_joinCols`](03-continuous_joinCols.md) | theorem | 50–53 | — | — | ⬜ | *not described yet* |
| 4 | [`measurePreserving_joinCols`](04-measurePreserving_joinCols.md) | theorem | 56–67 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `measurePreserving_fromRows`, `mul_joinCols`](05-measurePreserving_fromRows-and-1-more.md) | theorems | 70–80 | — | — | ⬜ | *not described yet* |
| 6 | [`toCol`](06-toCol.md) | def | 83–85 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `toCol_apply`, `measurePreserving_toCol`](07-toCol_apply-and-1-more.md) | theorems | 88–96 | — | — | ⬜ | *not described yet* |
| 8 | [`toCorner`](08-toCorner.md) | def | 99–101 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `toCorner_apply`, `measurePreserving_toCorner`](09-toCorner_apply-and-1-more.md) | theorems | 104–110 | — | — | ⬜ | *not described yet* |
| 10 | [`joinCol`](10-joinCol.md) | def | 113–115 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `joinCol_inl`, `joinCol_inr`, `continuous_joinCol`, `measurePreserving_joinCol`, `mul_toCol`, `mul_joinCol`, `toCorner_symm_apply`, `volume_eq_dirac_of_isEmpty`](11-joinCol_inl-and-7-more.md) | theorems | 118–160 | — | — | ⬜ | *not described yet* |
| 12 | [`measurePreserving_conjTranspose`](12-measurePreserving_conjTranspose.md) | theorem | 163–171 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `_root_.Measurable.matrix_mul`, `measurable_matrix_det`, `measurable_matrix_inv`](13-_root_.Measurable.matrix_mul-and-2-more.md) | theorems | 174–196 | — | — | ⬜ | *not described yet* |
| 14 | [`lintegral_eq_abs_det_mul_comp`](14-lintegral_eq_abs_det_mul_comp.md) | theorem | 199–209 | — | — | ⬜ | *not described yet* |
| 15 | [`lintegral_eq_det_mul_comp_mul_mul`](15-lintegral_eq_det_mul_comp_mul_mul.md) | theorem | 212–224 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `hermOfReal`, `gramCoords`](16-hermOfReal-and-1-more.md) | definitions | 227–238 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `conjTranspose_hermOfReal`, `skewCoords_I_smul_hermOfReal`, `hermOfReal_gramCoords`, `continuous_gramCoords`, `continuous_hermOfReal`](17-conjTranspose_hermOfReal-and-4-more.md) | theorems | 241–268 | — | — | ⬜ | *not described yet* |
| 18 | [`lintegral_eq_det_mul_comp_congruence`](18-lintegral_eq_det_mul_comp_congruence.md) | theorem | 271–287 | — | — | ⬜ | *not described yet* |
| 19 | [`hasFDerivAt_gramCoords`](19-hasFDerivAt_gramCoords.md) | theorem | 290–299 | — | — | ⬜ | *not described yet* |
| 20 | [`contDiff_gramCoords`](20-contDiff_gramCoords.md) | theorem | 302–308 | — | — | ⬜ | *not described yet* |
| 21 | [`skewAddHerm`](21-skewAddHerm.md) | def | 311–335 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `skewAddHerm_apply`, `skewAddHerm_symm_apply`](22-skewAddHerm_apply-and-1-more.md) | theorems | 338–343 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_linearMap_scale_entries`](23-exists_linearMap_scale_entries.md) | theorem | 346–357 | — | — | ⬜ | *not described yet* |
| 24 | [`norm_sq_skewAddHerm_of_scale`](24-norm_sq_skewAddHerm_of_scale.md) | theorem | 360–373 | — | — | ⬜ | *not described yet* |
| 25 | [`lintegral_eq_comp_skewAddHerm`](25-lintegral_eq_comp_skewAddHerm.md) | theorem | 376–419 | — | — | ⬜ | *not described yet* |
| 26 | [`lintegral_eq_skewOfReal_add_hermOfReal`](26-lintegral_eq_skewOfReal_add_hermOfReal.md) | theorem | 422–430 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_measurePreserving_hermBlocks`](27-exists_measurePreserving_hermBlocks.md) | theorem | 433–478 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_measurePreserving_hermCorner`](28-exists_measurePreserving_hermCorner.md) | theorem | 481–497 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Haar/CayleyChart.lean`](../CayleyChart.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Haar/GramPolar.lean`](../GramPolar.lean/README.md)
<!-- /frag:index -->
