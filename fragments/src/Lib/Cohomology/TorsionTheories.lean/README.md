<!-- frag:readme file src/Lib/Cohomology/TorsionTheories.lean -->
# `src/Lib/Cohomology/TorsionTheories.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1071 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [TorsionTheories.lean](../../../../../src/Lib/Cohomology/TorsionTheories.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–88 | — | — | ⬜ | *not described yet* |
| 2 | [`onePointFunctor`](02-onePointFunctor.md) | abbrev | 91–92 | — | — | ⬜ | *not described yet* |
| 3 | [`tensorPoint`](03-tensorPoint.md) | def | 95–107 | — | — | ⬜ | *not described yet* |
| 4 | [`TensorClassFamily`](04-TensorClassFamily.md) | abbrev | 110–114 | — | — | ⬜ | *not described yet* |
| 5 | [`IsTensorClass`](05-IsTensorClass.md) | structure | 117–132 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_isTensorClass`](06-exists_isTensorClass.md) | lemma | 135–198 | — | — | ⬜ | *not described yet* |
| 7 | [`surjective_restrict_of_quotient_sieve`](07-surjective_restrict_of_quotient_sieve.md) | lemma | 201–271 | — | — | ⬜ | *not described yet* |
| 8 | [`map_eq_zero_of_dies_along_quotient_sieve`](08-map_eq_zero_of_dies_along_quotient_sieve.md) | lemma | 274–294 | — | — | ⬜ | *not described yet* |
| 9 | [`surjective_and_map_eq_zero_of_quotient_sieve`](09-surjective_and_map_eq_zero_of_quotient_sieve.md) | lemma | 297–313 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `sectionLift`, `sectionMap`, `elementsProj`](10-sectionLift-and-2-more.md) | definitions | 316–332 | — | — | ⬜ | *not described yet* |
| 11 | [`Comparison.HasUniversalPoints.on_elements`](11-Comparison.HasUniversalPoints.on_elements.md) | lemma | 335–362 | — | — | ⬜ | *not described yet* |
| 12 | [`bijective_map_id`](12-bijective_map_id.md) | lemma | 365–368 | — | — | ⬜ | *not described yet* |
| 13 | [`hasUniversalPoints_reprBy_elements`](13-hasUniversalPoints_reprBy_elements.md) | lemma | 371–389 | — | — | ⬜ | *not described yet* |
| 14 | [`tautologicalSection`](14-tautologicalSection.md) | def | 392–394 | — | — | ⬜ | *not described yet* |
| 15 | [`hasUniversalPoints_elements`](15-hasUniversalPoints_elements.md) | lemma | 397–411 | — | — | ⬜ | *not described yet* |
| 16 | [`isBijective_relFreeAb_tautologicalSection`](16-isBijective_relFreeAb_tautologicalSection.md) | lemma | 414–437 | — | — | ⬜ | *not described yet* |
| 17 | [`bijective_totalH_iff_isBijective`](17-bijective_totalH_iff_isBijective.md) | lemma | 440–469 | — | — | ⬜ | *not described yet* |
| 18 | [`sliceEquiv`](18-sliceEquiv.md) | def | 472–506 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `InvertsPrime`, `TestOver`, `TestOver.toTest`, `ringOf`, `locConstAlong`](19-InvertsPrime-and-4-more.md) | definitions | 509–541 | — | — | ⬜ | *not described yet* |
| 20 | [`TorsionCoeff`](20-TorsionCoeff.md) | structure | 544–554 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `IdealFamily`, `killingMaps`](21-IdealFamily-and-1-more.md) | definitions | 557–573 | — | — | ⬜ | *not described yet* |
| 22 | [`Theory`](22-Theory.md) | structure | 576–593 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `IdealFamily.whisker`, `IdealFamily.botLocus`, `IdealFamily.topLocus`](23-IdealFamily.whisker-and-2-more.md) | definitions | 596–616 | — | — | ⬜ | *not described yet* |
| 24 | [`IdealFamily.exists_notMem_eq_top`](24-IdealFamily.exists_notMem_eq_top.md) | lemma | 619–627 | — | — | ⬜ | *not described yet* |
| 25 | [`IdealFamily.zerosCoeff`](25-IdealFamily.zerosCoeff.md) | def | 630–638 | — | — | ⬜ | *not described yet* |
| 26 | [`IdealFamily.toZerosCoeff`](26-IdealFamily.toZerosCoeff.md) | def | 641–645 | — | — | ⬜ | *not described yet* |
| 27 | [`IdealFamily.bijective_toZerosCoeff`](27-IdealFamily.bijective_toZerosCoeff.md) | lemma | 648–658 | — | — | ⬜ | *not described yet* |
| 28 | [`IsCohomDense.isCohomEquiv_of_bijective_on`](28-IsCohomDense.isCohomEquiv_of_bijective_on.md) | lemma | 661–680 | — | — | ⬜ | *not described yet* |
| 29 | [`TestOver.exists_quotient`](29-TestOver.exists_quotient.md) | lemma | 683–712 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_locConst_eq_const`](30-exists_locConst_eq_const.md) | lemma | 715–729 | — | — | ⬜ | *not described yet* |
| 31 | [`Theory.locallyConstant`](31-Theory.locallyConstant.md) | def | 732–767 | — | — | ⬜ | *not described yet* |
| 32 | [`oneLocConst`](32-oneLocConst.md) | def | 770–775 | — | — | ⬜ | *not described yet* |
| 33 | [`TorsionCoeff.onElements`](33-TorsionCoeff.onElements.md) | def | 778–802 | — | — | ⬜ | *not described yet* |
| 34 | [`Theory.onElements`](34-Theory.onElements.md) | def | 805–818 | — | — | ⬜ | *not described yet* |
| 35 | [`Theory.isZariskiLocallyTop_ker_toZerosCoeff`](35-Theory.isZariskiLocallyTop_ker_toZerosCoeff.md) | lemma | 821–842 | — | — | ⬜ | *not described yet* |
| 36 | [`Theory.isCohomDense_botLocus`](36-Theory.isCohomDense_botLocus.md) | lemma | 845–886 | — | — | ⬜ | *not described yet* |
| 37 | [`Theory.onZeros`](37-Theory.onZeros.md) | def | 889–903 | — | — | ⬜ | *not described yet* |
| 38 | [`TorsionCoeff.nsmul_totalH_eq_zero`](38-TorsionCoeff.nsmul_totalH_eq_zero.md) | lemma | 906–913 | — | — | ⬜ | *not described yet* |
| 39 | [`shortExact_nsmul_abCoker`](39-shortExact_nsmul_abCoker.md) | lemma | 916–927 | — | — | ⬜ | *not described yet* |
| 40 | [`TorsionCoeff.pullbackAlong_abCoker_pi_surjective`](40-TorsionCoeff.pullbackAlong_abCoker_pi_surjective.md) | lemma | 930–943 | — | — | ⬜ | *not described yet* |
| 41 | [`IdealFamily.constToZeros`](41-IdealFamily.constToZeros.md) | def | 946–958 | — | — | ⬜ | *not described yet* |
| 42 | [`IdealFamily.constToZeros_zsmul_mk`](42-IdealFamily.constToZeros_zsmul_mk.md) | lemma | 961–973 | — | — | ⬜ | *not described yet* |
| 43 | [`IdealFamily.isCohomEquiv_constToZeros`](43-IdealFamily.isCohomEquiv_constToZeros.md) | lemma | 976–1028 | — | — | ⬜ | *not described yet* |
| 44 | [`TorsionCoeff.pullbackAlong_oneLocConst_surjective`](44-TorsionCoeff.pullbackAlong_oneLocConst_surjective.md) | lemma | 1031–1071 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/Defs.lean`](../../Adelic/Unitary/Defs.lean/README.md) · [`src/Lib/Cohomology/Etale/RelativeChains.lean`](../Etale/RelativeChains.lean/README.md) · [`src/Lib/Cohomology/LerayHirsch.lean`](../LerayHirsch.lean/README.md) · [`src/Lib/General/Algebra/CohomologyBaseChange.lean`](../../General/Algebra/CohomologyBaseChange.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/ExtCocycles.lean`](../../PadicComparison/HodgeTate/ExtCocycles.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/ProjectiveLine/ChernClass.lean`](../ProjectiveLine/ChernClass.lean/README.md) · [`src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`](../../PadicComparison/Primitive/PeriodCoefficients.lean/README.md)
<!-- /frag:index -->
