<!-- frag:readme file src/Lib/Cohomology/Etale/Basic.lean -->
# `src/Lib/Cohomology/Etale/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1363 · **Fragments:** 61 · **Reviewed:** 0/61 · **Source:** [Basic.lean](../../../../../../src/Lib/Cohomology/Etale/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance : CoeFun (D ⥤ T) fun _ ↦ D → T`, `instance {F G : D ⥤ T} : CoeFun (F ⟶ G) fun _ ↦ ∀ A : D, F…`, `instance {F : D ⥤ Type _} : CoeFun (Subfunctor F) fun _ ↦ ∀…`, `AbFunctor`, `HasAbFunctorExt`, `cech`, `cech.proj`, `sigma`, `sigma.ι`, `instance : HasAbFunctorExt C`](02-instance-CoeFun-D-T-fun-_-D-T-and-9-more.md) | definitions | 66–120 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `H`, `freeAb`, `liftCoeff`, `reprFunctor`, `reprBy`, `reprMap`, `restrictAlong`, `H.map`, `H.push`, `H.pushHom`](03-H-and-9-more.md) | definitions | 123–171 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `CoeffAction`, `instance [CoeffAction R F] (n : ℕ) : Module R (H N F n)`, `IsCohomEquiv`, `Comparison`, `Comparison.id`, `Comparison.pull`, `toArrowFunctor`, `cechFunctor`, `fibreProd`, `fibreProd.fst`](04-CoeffAction-and-9-more.md) | definitions | 174–236 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `fibreProd.snd`, `pointMap`, `sigma.desc`, `_root_.CategoryTheory.Subfunctor.whisker`, `IsCohomDense`, `IsQuotientByElem`](05-fibreProd.snd-and-5-more.md) | definitions | 239–276 | — | — | ⬜ | *not described yet* |
| 6 | [`HasPartitions`](06-HasPartitions.md) | structure | 279–291 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `IsZariskiLocallyTop`, `HasZariskiDescent`](07-IsZariskiLocallyTop-and-1-more.md) | definitions | 294–305 | — | — | ⬜ | *not described yet* |
| 8 | [`IsZariskiLocallyTop.whisker`](08-IsZariskiLocallyTop.whisker.md) | lemma | 308–316 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `IsPointwiseSurjective`, `freeAbMap`, `IsComparableRing`, `Cancels`](09-IsPointwiseSurjective-and-3-more.md) | definitions | 319–341 | — | — | ⬜ | *not described yet* |
| 10 | [`Cancels.mono`](10-Cancels.mono.md) | lemma | 344–357 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `piAbFunctor`, `piAbFunctor.π`, `AllBijective`](11-piAbFunctor-and-2-more.md) | definitions | 360–374 | — | — | ⬜ | *not described yet* |
| 12 | [`isoOfAppBijective`](12-isoOfAppBijective.md) | abbrev | 377–389 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `IsAbsIntegrallyClosedLocal`, `IsTest`, `TestRing`, `testIncl`, `PointFunctor`, `locConstSpec`, `locConstCoeff`, `mapOnTests`, `TestCohomology.map`, `IsTestCohomEquiv`](13-IsAbsIntegrallyClosedLocal-and-9-more.md) | definitions | 392–473 | — | — | ⬜ | *not described yet* |
| 14 | [`HasCohomDenseImage`](14-HasCohomDenseImage.md) | abbrev | 476–478 | — | — | ⬜ | *not described yet* |
| 15 | [`pointsToBase`](15-pointsToBase.md) | def | 481–492 | — | — | ⬜ | *not described yet* |
| 16 | [`baseRingMap`](16-baseRingMap.md) | def | 495–497 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `reprBy_map_down`, `baseRingMap_map`](17-reprBy_map_down-and-1-more.md) | theorems | 500–509 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `zeroPoints`, `unitPoints`, `baseChangeOf`](18-zeroPoints-and-2-more.md) | definitions | 512–529 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `instance : IsAbsIntegrallyClosedLocal K`, `instance (V : ValuationSubring K) : IsAbsIntegrallyClosedLo…`](19-instance-IsAbsIntegrallyClosedLocal-K-and-1-more.md) | definitions | 531–563 | — | — | ⬜ | *not described yet* |
| 20 | [`locallyConstant_mem_of_indicator`](20-locallyConstant_mem_of_indicator.md) | lemma | 566–591 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_map_dvd_of_mem_map`](21-exists_map_dvd_of_mem_map.md) | lemma | 594–613 | — | — | ⬜ | *not described yet* |
| 22 | [`isTest_of_preValuationRing`](22-isTest_of_preValuationRing.md) | lemma | 616–628 | — | — | ⬜ | *not described yet* |
| 23 | [`IsTest.pi`](23-IsTest.pi.md) | lemma | 631–655 | — | — | ⬜ | *not described yet* |
| 24 | [`IsTest.isComparableRing_of_associated`](24-IsTest.isComparableRing_of_associated.md) | lemma | 658–674 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `IsComparableRing.id`, `exists_associated_localization`, `IsTest.localization`, `IsTest.quotient`](25-IsComparableRing.id-and-3-more.md) | theorems | 677–705 | — | — | ⬜ | *not described yet* |
| 26 | [`IsTest.exists_valuationSubring_atPrime`](26-IsTest.exists_valuationSubring_atPrime.md) | lemma | 708–748 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `instance [IsAbsIntegrallyClosedLocal A] : IsAlgClosed (Resi…`, `abbrev`](27-instance-IsAbsIntegrallyClosedLocal-A-IsAlgClosed-and-1-more.md) | definitions | 751–784 | — | — | ⬜ | *not described yet* |
| 28 | [`H.smul_eq_push`](28-H.smul_eq_push.md) | lemma | 787–790 | — | — | ⬜ | *not described yet* |
| 29 | [`instance : IsGrothendieckAbelian.{1} (AbFunctor C)`](29-instance-IsGrothendieckAbelian.-1-AbFunctor-C.md) | instance | 793–800 | — | — | ⬜ | *not described yet* |
| 30 | [`H.dimension_shift_induction`](30-H.dimension_shift_induction.md) | lemma | 803–827 | — | — | ⬜ | *not described yet* |
| 31 | [`mapExactFunctor_mapExactFunctor`](31-mapExactFunctor_mapExactFunctor.md) | lemma | 830–836 | — | — | ⬜ | *not described yet* |
| 32 | [`mapExactFunctor_naturality`](32-mapExactFunctor_naturality.md) | lemma | 839–854 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `map_id`, `map_comp`, `push_comp`](33-map_id-and-2-more.md) | theorems | 857–866 | — | — | ⬜ | *not described yet* |
| 34 | [`mapHom`](34-mapHom.md) | def | 869–871 | — | — | ⬜ | *not described yet* |
| 35 | [`map_push`](35-map_push.md) | lemma | 874–874 | — | — | ⬜ | *not described yet* |
| 36 | [`mapₗ`](36-mapl.md) | def | 877–880 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `mapExactFunctor_restrictAlong_id`, `IsCohomEquiv.of_isIso`, `Comparison.pull_push`, `Comparison.id_pull`](37-mapExactFunctor_restrictAlong_id-and-3-more.md) | theorems | 883–913 | — | — | ⬜ | *not described yet* |
| 38 | [`Comparison.trans`](38-Comparison.trans.md) | abbrev | 916–920 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `IsCohomEquiv.comp_iff`, `pull_id_eq_push`](39-IsCohomEquiv.comp_iff-and-1-more.md) | theorems | 923–939 | — | — | ⬜ | *not described yet* |
| 40 | [`pull_whiskerRight`](40-pull_whiskerRight.md) | lemma | 942–957 | — | — | ⬜ | *not described yet* |
| 41 | [`map_pull_eq_pull_map`](41-map_pull_eq_pull_map.md) | lemma | 960–969 | — | — | ⬜ | *not described yet* |
| 42 | [`pull_trans`](42-pull_trans.md) | lemma | 972–990 | — | — | ⬜ | *not described yet* |
| 43 | [Short definitions: `moduleCoeff`, `instance : CoeffAction k (moduleCoeff F)`, `CommAlg`, `CommAlg.homOfRingHom`, `restrictAlg`, `specAlg`, `algPoints`, `algPointsOf`](43-moduleCoeff-and-7-more.md) | definitions | 993–1060 | — | — | ⬜ | *not described yet* |
| 44 | [`fst_surjective_and_kerIdeal_sq_eq_bot`](44-fst_surjective_and_kerIdeal_sq_eq_bot.md) | lemma | 1062–1091 | — | — | ⬜ | *not described yet* |
| 45 | [Short definitions: `SqZeroExt.fst`, `PointsIn`, `PointsIn.map`](45-SqZeroExt.fst-and-2-more.md) | definitions | 1094–1107 | — | — | ⬜ | *not described yet* |
| 46 | [`IsTangentPoly`](46-IsTangentPoly.md) | def | 1110–1133 | — | — | ⬜ | *not described yet* |
| 47 | [`IsNullFamily`](47-IsNullFamily.md) | def | 1136–1151 | — | — | ⬜ | *not described yet* |
| 48 | [`CongruenceRelation`](48-CongruenceRelation.md) | def | 1154–1163 | — | — | ⬜ | *not described yet* |
| 49 | [`IsGaloisCovering`](49-IsGaloisCovering.md) | structure | 1166–1181 | — | — | ⬜ | *not described yet* |
| 50 | [`freeAb.desc`](50-freeAb.desc.md) | def | 1184–1208 | — | — | ⬜ | *not described yet* |
| 51 | [`freeAb.desc_of`](51-freeAb.desc_of.md) | lemma | 1211–1219 | — | — | ⬜ | *not described yet* |
| 52 | [Short theorems: `freeAb.hom_ext`, `freeAb.map_of`](52-freeAb.hom_ext-and-1-more.md) | theorems | 1222–1233 | — | — | ⬜ | *not described yet* |
| 53 | [Short definitions: `freeAb.homEquiv`, `homReprEquiv`](53-freeAb.homEquiv-and-1-more.md) | definitions | 1236–1249 | — | — | ⬜ | *not described yet* |
| 54 | [`homReprEquiv_comp`](54-homReprEquiv_comp.md) | lemma | 1252–1256 | — | — | ⬜ | *not described yet* |
| 55 | [`instance : Projective (freeAb (reprBy A))`](55-instance-Projective-freeAb-reprBy-A.md) | instance | 1259–1267 | — | — | ⬜ | *not described yet* |
| 56 | [`sum_app_apply`](56-sum_app_apply.md) | lemma | 1270–1273 | — | — | ⬜ | *not described yet* |
| 57 | [Short definitions: `abCoker`, `abCoker.π`, `instance : Epi (abCoker.π α)`, `relFreeAb`, `relFreeAb.π`, `relFreeAb.mk`](57-abCoker-and-5-more.md) | definitions | 1276–1308 | — | — | ⬜ | *not described yet* |
| 58 | [`exact_of_app`](58-exact_of_app.md) | lemma | 1311–1327 | — | — | ⬜ | *not described yet* |
| 59 | [`shortExact_of_app`](59-shortExact_of_app.md) | lemma | 1330–1339 | — | — | ⬜ | *not described yet* |
| 60 | [`abCoker.desc`](60-abCoker.desc.md) | def | 1342–1347 | — | — | ⬜ | *not described yet* |
| 61 | [`relFreeAb.hom_ext`](61-relFreeAb.hom_ext.md) | lemma | 1350–1363 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/AbsIntegrallyClosed.lean`](../../../General/Algebra/AbsIntegrallyClosed.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Witt/IwasawaDecomposition.lean`](../../../Adelic/Witt/IwasawaDecomposition.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/AlgebraicValues.lean`](../../../ClassField/HeckeCharacter/AlgebraicValues.lean/README.md) · [`src/Lib/General/Algebra/LongExactSequences.lean`](../../../General/Algebra/LongExactSequences.lean/README.md) · [`src/Lib/General/Algebra/MultivariatePolynomials.lean`](../../../General/Algebra/MultivariatePolynomials.lean/README.md) · [`src/Lib/General/Geometry/GeometricPoints.lean`](../../../General/Geometry/GeometricPoints.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Pairings.lean`](../../../Shimura/AbelianScheme/Pairings.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AdelicFrames.lean`](../../../Shimura/Uniformisation/AdelicFrames.lean/README.md) · [`src/New/Derivatives/Divisibility/NullFrames.lean`](../../../../New/Derivatives/Divisibility/NullFrames.lean/README.md) · [`src/New/Spanning/Frames/RealBandLimits.lean`](../../../../New/Spanning/Frames/RealBandLimits.lean/README.md)
<!-- /frag:index -->
