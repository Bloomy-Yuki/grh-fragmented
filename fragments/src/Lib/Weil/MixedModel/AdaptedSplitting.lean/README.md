<!-- frag:readme file src/Lib/Weil/MixedModel/AdaptedSplitting.lean -->
# `src/Lib/Weil/MixedModel/AdaptedSplitting.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 358 · **Fragments:** 14 · **Reviewed:** 0/14 · **Source:** [AdaptedSplitting.lean](../../../../../../src/Lib/Weil/MixedModel/AdaptedSplitting.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports](01-imports.md) | imports | 2–2 | — | — | ⬜ | *not described yet* |
| 2 | [`Matrix.submatrix_conjTranspose_mul_mul`](02-Matrix.submatrix_conjTranspose_mul_mul.md) | lemma | 5–57 | — | — | ⬜ | *not described yet* |
| 3 | [`New.hyperbolicSplitting`](03-New.hyperbolicSplitting.md) | def | 60–81 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `IsBaseAdapted`, `removePlanes`](04-IsBaseAdapted-and-1-more.md) | definitions | 84–111 | — | — | ⬜ | *not described yet* |
| 5 | [`instance : IsBaseAdapted (removePlanes p V)`](05-instance-IsBaseAdapted-removePlanes-p-V.md) | instance | 114–122 | — | — | ⬜ | *not described yet* |
| 6 | [`adaptedHomBasis`](06-adaptedHomBasis.md) | def | 125–145 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `frameAt_homSource`, `homSlice_eq_adapted_slice`](07-frameAt_homSource-and-1-more.md) | theorems | 148–167 | — | — | ⬜ | *not described yet* |
| 8 | [`IsOrthoIntegral.kronecker`](08-IsOrthoIntegral.kronecker.md) | lemma | 170–189 | — | — | ⬜ | *not described yet* |
| 9 | [`isAdapted_homSource`](09-isAdapted_homSource.md) | lemma | 192–230 | — | — | ⬜ | *not described yet* |
| 10 | [`instance [hD : IsBaseAdapted D] : IsBaseAdapted D.symm`](10-instance-hD-IsBaseAdapted-D-IsBaseAdapted-D.symm.md) | instance | 233–255 | — | — | ⬜ | *not described yet* |
| 11 | [`isIntMatrix_kAdelic_and_lCoord`](11-isIntMatrix_kAdelic_and_lCoord.md) | lemma | 258–274 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_isBaseAdapted_reindex`](12-exists_isBaseAdapted_reindex.md) | lemma | 277–295 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_isBaseAdapted_comp_removePlanes`](13-exists_isBaseAdapted_comp_removePlanes.md) | lemma | 298–339 | — | — | ⬜ | *not described yet* |
| 14 | [`instance [hD : IsBaseAdapted D] {r : n₁ → ℤˣ} {W : Space E…`](14-instance-hD-IsBaseAdapted-D-r-n1-Zx-W-Space-E.md) | instance | 342–358 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/MixedModel.lean`](../../DualPair/MixedModel.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/OneVector/SiegelClassSum.lean`](../../../SiegelWeil/OneVector/SiegelClassSum.lean/README.md) · [`src/Lib/SiegelWeil/SingularForms/UnimodularCoefficients.lean`](../../../SiegelWeil/SingularForms/UnimodularCoefficients.lean/README.md) · [`src/Lib/SiegelWeil/Tower/LineTerms.lean`](../../../SiegelWeil/Tower/LineTerms.lean/README.md) · [`src/New/UpperBound/Seesaw/EdgePairEvaluation.lean`](../../../../New/UpperBound/Seesaw/EdgePairEvaluation.lean/README.md)
<!-- /frag:index -->
