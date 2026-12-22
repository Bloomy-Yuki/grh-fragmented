<!-- frag:readme file src/Lib/General/Groups/BesselGroups.lean -->
# `src/Lib/General/Groups/BesselGroups.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 354 · **Fragments:** 16 · **Reviewed:** 0/16 · **Source:** [BesselGroups.lean](../../../../../../src/Lib/General/Groups/BesselGroups.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–38 | — | — | ⬜ | *not described yet* |
| 2 | [`Shape`](02-Shape.md) | structure | 41–52 | — | — | ⬜ | *not described yet* |
| 3 | [`kroneckerPi`](03-kroneckerPi.md) | def | 55–66 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `kroneckerPi_mul`, `kroneckerPi_one`, `kroneckerPi_map`](04-kroneckerPi_mul-and-2-more.md) | theorems | 69–84 | — | — | ⬜ | *not described yet* |
| 5 | [`wave`](05-wave.md) | def | 87–88 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_wave`](06-norm_wave.md) | lemma | 91–92 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `SplitIndex`, `Shape.MiddleIndex`, `Shape.BesselIndex`, `Shape.n`, `Shape.indexX₀`, `Shape.z`, `Shape.top`, `Shape.Form`, `Shape.k`, `Shape.r`](07-SplitIndex-and-9-more.md) | definitions | 95–137 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `BesselIndex.level`, `eStar`, `Floors.hyperbolicGram`, `Shape.besselFrame`, `Shape.middleGram`, `Shape.Form.splitGram`, `parabolic`](08-BesselIndex.level-and-6-more.md) | definitions | 140–184 | — | — | ⬜ | *not described yet* |
| 9 | [`blockHom`](09-blockHom.md) | def | 187–198 | — | — | ⬜ | *not described yet* |
| 10 | [`agreeWithOneOn`](10-agreeWithOneOn.md) | def | 201–225 | — | — | ⬜ | *not described yet* |
| 11 | [`unitriangular`](11-unitriangular.md) | abbrev | 228–231 | — | — | ⬜ | *not described yet* |
| 12 | [`mem_agreeWithOneOn`](12-mem_agreeWithOneOn.md) | lemma | 234–238 | — | — | ⬜ | *not described yet* |
| 13 | [`conj_mem_unitriangular`](13-conj_mem_unitriangular.md) | lemma | 241–259 | — | — | ⬜ | *not described yet* |
| 14 | [`det_eq_one_of_unitriangular`](14-det_eq_one_of_unitriangular.md) | lemma | 262–272 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `leadingMinor`, `Filling.scaleAt`, `frameImage`, `Shape.Form.frameGram`, `Shape.Form.G`, `frameMatrix`, `Shape.Form.besselU`, `Shape.Form.besselFixer`, `Shape.Form.besselU0`](15-leadingMinor-and-8-more.md) | definitions | 275–327 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `levi`, `parahoric`](16-levi-and-1-more.md) | definitions | 330–354 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Groups/CongruenceSubgroups.lean`](../CongruenceSubgroups.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/LineCount.lean`](../../../Adelic/TraceFormula/LineCount.lean/README.md) · [`src/Lib/General/LinearAlgebra/IntegralLattices.lean`](../../LinearAlgebra/IntegralLattices.lean/README.md) · [`src/Lib/LocalGL/Green/HallAlgebra.lean`](../../../LocalGL/Green/HallAlgebra.lean/README.md) · [`src/New/Spanning/MainTerm/SieveSystem.lean`](../../../../New/Spanning/MainTerm/SieveSystem.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/InvariantAverage.lean`](../../../../New/UpperBound/ElementaryDivisors/InvariantAverage.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/TwistingData.lean`](../../../../New/UpperBound/ElementaryDivisors/TwistingData.lean/README.md)
<!-- /frag:index -->
