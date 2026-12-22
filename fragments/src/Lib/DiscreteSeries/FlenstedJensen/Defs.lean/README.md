<!-- frag:readme file src/Lib/DiscreteSeries/FlenstedJensen/Defs.lean -->
# `src/Lib/DiscreteSeries/FlenstedJensen/Defs.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 490 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [Defs.lean](../../../../../../src/Lib/DiscreteSeries/FlenstedJensen/Defs.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`unitaryLie`](02-unitaryLie.md) | def | 69–77 | — | — | ⬜ | *not described yet* |
| 3 | [`expU`](03-expU.md) | def | 80–90 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `weightMinors`, `gapThreshold`, `twoRho`, `paramAddRho`, `weylDimensionPoly`, `maxCompactU`, `instance : CompactSpace (maxCompactU ε)`, `haarK`, `entryMask`, `blockDiagPart`](04-weightMinors-and-9-more.md) | definitions | 93–152 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `HCParam`, `toHCParam`, `compactForm`, `kTypeNormSq`](05-HCParam-and-3-more.md) | definitions | 155–175 | — | — | ⬜ | *not described yet* |
| 6 | [`HasGap`](06-HasGap.md) | class | 178–186 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `HasLargeGap`, `lowestKType`, `casimirValue`, `flenstedJensen`, `dsCoeff`, `formalDegree`, `dsKernel`](07-HasLargeGap-and-6-more.md) | definitions | 189–229 | — | — | ⬜ | *not described yet* |
| 8 | [`negCount`](08-negCount.md) | def | 232–244 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `negCount_neg_add`, `negCount_sumElim`, `negCount_one`, `negCount_neg_one`, `negCount_one_and_neg_one`](09-negCount_neg_add-and-4-more.md) | theorems | 247–265 | — | — | ⬜ | *not described yet* |
| 10 | [`_root_.New.exists_equiv_comp_eq_of_negCount_eq`](10-_root_.New.exists_equiv_comp_eq_of_negCount_eq.md) | lemma | 268–286 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `abs_twoRho_le`, `twoRho_neg`](11-abs_twoRho_le-and-1-more.md) | theorems | 289–316 | — | — | ⬜ | *not described yet* |
| 12 | [`card_lt_add_card_gt_add_one`](12-card_lt_add_card_gt_add_one.md) | theorem | 319–330 | — | — | ⬜ | *not described yet* |
| 13 | [`two_mul_paramAddRho`](13-two_mul_paramAddRho.md) | theorem | 333–342 | — | — | ⬜ | *not described yet* |
| 14 | [`two_mul_lowestKType`](14-two_mul_lowestKType.md) | theorem | 345–366 | — | — | ⬜ | *not described yet* |
| 15 | [`abs_lowestKType_le`](15-abs_lowestKType_le.md) | theorem | 369–380 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `HCParam.HasGap.mono`, `HCParam.HasGap.signs_one`, `HCParam.HasGap.neg`](16-HCParam.HasGap.mono-and-2-more.md) | theorems | 383–398 | — | — | ⬜ | *not described yet* |
| 17 | [`lowestKType_neg`](17-lowestKType_neg.md) | theorem | 401–409 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `diagChar`, `IsBorelMatrix`, `IsKDominant`, `IsPosFirstOrder`, `HasHolGap`, `blockDiagAlg`, `IsHolOfWeight`, `holMinors`, `holMinorsPi`](18-diagChar-and-8-more.md) | definitions | 412–479 | — | — | ⬜ | *not described yet* |
| 19 | [`diagTorus`](19-diagTorus.md) | def | 482–490 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Haar/CayleyChart.lean`](../../Haar/CayleyChart.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Rigidity/RepresentationsAndCasimirs.lean`](../../Rigidity/RepresentationsAndCasimirs.lean/README.md) · [`src/Lib/General/Algebra/ResidueSums.lean`](../../../General/Algebra/ResidueSums.lean/README.md) · [`src/Lib/General/LinearAlgebra/MatricesNearIdentity.lean`](../../../General/LinearAlgebra/MatricesNearIdentity.lean/README.md) · [`src/Lib/General/LinearAlgebra/MinorProducts.lean`](../../../General/LinearAlgebra/MinorProducts.lean/README.md)
<!-- /frag:index -->
