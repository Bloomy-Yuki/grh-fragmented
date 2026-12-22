<!-- frag:readme file src/Lib/PadicComparison/HodgeTate/GenericFibre.lean -->
# `src/Lib/PadicComparison/HodgeTate/GenericFibre.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 550 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [GenericFibre.lean](../../../../../../src/Lib/PadicComparison/HodgeTate/GenericFibre.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–39 | — | — | ⬜ | *not described yet* |
| 2 | [`GenericRing`](02-GenericRing.md) | abbrev | 42–43 | — | — | ⬜ | *not described yet* |
| 3 | [`eq_zero_of_algebraMap_genericRing`](03-eq_zero_of_algebraMap_genericRing.md) | lemma | 46–56 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `EmbeddedInQpBar`, `algebraGenericRing`, `genericStructureMap`](04-EmbeddedInQpBar-and-2-more.md) | definitions | 59–88 | — | — | ⬜ | *not described yet* |
| 5 | [`genericStructureMap_coe`](05-genericStructureMap_coe.md) | lemma | 91–97 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `instance : IsScalarTower OC ℂ_[p] c.GenericRing`, `thetaGeneric`](06-instance-IsScalarTower-OC-C_-p-c.GenericRing-and-1-more.md) | definitions | 100–110 | — | — | ⬜ | *not described yet* |
| 7 | [`thetaGeneric_algebraMap_ainf`](07-thetaGeneric_algebraMap_ainf.md) | lemma | 113–121 | — | — | ⬜ | *not described yet* |
| 8 | [`thetaGeneric_mu`](08-thetaGeneric_mu.md) | lemma | 124–127 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `Thickening`, `thickeningProj`, `isLocalization_genericRing`](09-Thickening-and-2-more.md) | definitions | 130–146 | — | — | ⬜ | *not described yet* |
| 10 | [`thickeningProj_surjective`](10-thickeningProj_surjective.md) | lemma | 149–155 | — | — | ⬜ | *not described yet* |
| 11 | [`ker_thetaGeneric_eq_span_xi`](11-ker_thetaGeneric_eq_span_xi.md) | lemma | 158–166 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `thickeningProj_surjective_and_ker_thetaGeneric`, `ker_thickeningProj_sq`](12-thickeningProj_surjective_and_ker_thetaGeneric-and-1-more.md) | theorems | 169–177 | — | — | ⬜ | *not described yet* |
| 13 | [`existsUnique_lift_thickening`](13-existsUnique_lift_thickening.md) | lemma | 180–206 | — | — | ⬜ | *not described yet* |
| 14 | [`uniqueLift`](14-uniqueLift.md) | def | 209–212 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `thickeningProj_uniqueLift`, `eq_uniqueLift`](15-thickeningProj_uniqueLift-and-1-more.md) | theorems | 215–225 | — | — | ⬜ | *not described yet* |
| 16 | [`mapGeneric`](16-mapGeneric.md) | def | 228–239 | — | — | ⬜ | *not described yet* |
| 17 | [`mapGeneric_algebraMap`](17-mapGeneric_algebraMap.md) | lemma | 242–246 | — | — | ⬜ | *not described yet* |
| 18 | [`mapThickening`](18-mapThickening.md) | def | 249–258 | — | — | ⬜ | *not described yet* |
| 19 | [`thickeningProj_mapThickening`](19-thickeningProj_mapThickening.md) | lemma | 261–269 | — | — | ⬜ | *not described yet* |
| 20 | [`mapThickening_uniqueLift`](20-mapThickening_uniqueLift.md) | lemma | 272–282 | — | — | ⬜ | *not described yet* |
| 21 | [`genericAlg`](21-genericAlg.md) | def | 285–292 | — | — | ⬜ | *not described yet* |
| 22 | [`genericTest`](22-genericTest.md) | def | 295–306 | — | — | ⬜ | *not described yet* |
| 23 | [`genericCoeff`](23-genericCoeff.md) | abbrev | 309–310 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_periodAlg_iso_genericAlg`](24-exists_periodAlg_iso_genericAlg.md) | lemma | 313–350 | — | — | ⬜ | *not described yet* |
| 25 | [Short definitions: `instance : Algebra k ℂ_[p]`, `instance : CoeffAction k genericCoeff`, `genericOver`, `instance : Algebra k c.Thickening`](25-instance-Algebra-k-C_-p-and-3-more.md) | definitions | 353–370 | — | — | ⬜ | *not described yet* |
| 26 | [`thickeningOver`](26-thickeningOver.md) | def | 373–383 | — | — | ⬜ | *not described yet* |
| 27 | [`hasZariskiDescent_genericOver`](27-hasZariskiDescent_genericOver.md) | lemma | 386–401 | — | — | ⬜ | *not described yet* |
| 28 | [Short definitions: `proj`, `mulMu`](28-proj-and-1-more.md) | definitions | 404–425 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `mulMu_thickeningProj`, `proj_mulMu`](29-mulMu_thickeningProj-and-1-more.md) | theorems | 428–440 | — | — | ⬜ | *not described yet* |
| 30 | [`mulMu_proj_mul`](30-mulMu_proj_mul.md) | lemma | 443–450 | — | — | ⬜ | *not described yet* |
| 31 | [`map_mulMu`](31-map_mulMu.md) | lemma | 453–460 | — | — | ⬜ | *not described yet* |
| 32 | [`isLeftRegular_xi`](32-isLeftRegular_xi.md) | lemma | 463–487 | — | — | ⬜ | *not described yet* |
| 33 | [`exact_mulMu_proj`](33-exact_mulMu_proj.md) | lemma | 490–535 | — | — | ⬜ | *not described yet* |
| 34 | [`teichmullerLift`](34-teichmullerLift.md) | def | 538–550 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicComparison/Completion.lean`](../../Completion.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCovers.lean`](../../Descent/TestCovers.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/CrystallineRings.lean`](../../../PadicHodge/PeriodRings/CrystallineRings.lean/README.md)

**Used by files:** [`src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`](../../Primitive/PeriodCoefficients.lean/README.md)
<!-- /frag:index -->
