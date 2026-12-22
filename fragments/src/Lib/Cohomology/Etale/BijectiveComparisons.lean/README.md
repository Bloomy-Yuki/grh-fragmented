<!-- frag:readme file src/Lib/Cohomology/Etale/BijectiveComparisons.lean -->
# `src/Lib/Cohomology/Etale/BijectiveComparisons.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1031 · **Fragments:** 49 · **Reviewed:** 0/49 · **Source:** [BijectiveComparisons.lean](../../../../../../src/Lib/Cohomology/Etale/BijectiveComparisons.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–80 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `witnessed`, `reindexWitness`, `boundary`](02-witnessed-and-2-more.md) | definitions | 83–104 | — | — | ⬜ | *not described yet* |
| 3 | [`boundary_comp_boundary`](03-boundary_comp_boundary.md) | lemma | 107–118 | — | — | ⬜ | *not described yet* |
| 4 | [`boundaryFromCoker`](04-boundaryFromCoker.md) | def | 121–124 | — | — | ⬜ | *not described yet* |
| 5 | [`proj_comp_boundaryFromCoker`](05-proj_comp_boundaryFromCoker.md) | lemma | 127–129 | — | — | ⬜ | *not described yet* |
| 6 | [`noWitness`](06-noWitness.md) | def | 132–137 | — | — | ⬜ | *not described yet* |
| 7 | [`proj_boundary_of_eq_zero`](07-proj_boundary_of_eq_zero.md) | lemma | 140–149 | — | — | ⬜ | *not described yet* |
| 8 | [`shortExact_boundaryFromCoker`](08-shortExact_boundaryFromCoker.md) | lemma | 152–174 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `boundaryFromCoker_comp_π`, `shortExact_boundaryFromCoker_π`](09-boundaryFromCoker_comp_-and-1-more.md) | theorems | 177–184 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `fromRel`, `universalClass`](10-fromRel-and-1-more.md) | definitions | 187–206 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `universalClass_zero`, `universalClass_succ`](11-universalClass_zero-and-1-more.md) | theorems | 209–216 | — | — | ⬜ | *not described yet* |
| 12 | [`cocycleClass`](12-cocycleClass.md) | def | 219–224 | — | — | ⬜ | *not described yet* |
| 13 | [`cocycleClass_apply`](13-cocycleClass_apply.md) | lemma | 227–229 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_map_extClass_comp`](14-exists_map_extClass_comp.md) | lemma | 232–258 | — | — | ⬜ | *not described yet* |
| 15 | [`map_cocycleClass`](15-map_cocycleClass.md) | lemma | 261–315 | — | — | ⬜ | *not described yet* |
| 16 | [`pull_cocycleClass`](16-pull_cocycleClass.md) | lemma | 318–360 | — | — | ⬜ | *not described yet* |
| 17 | [`IsClosedClass`](17-IsClosedClass.md) | def | 363–391 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `IsClosedClass.iff_of_isIso`, `H.subsingleton_of_id_eq_zero`](18-IsClosedClass.iff_of_isIso-and-1-more.md) | theorems | 394–409 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `StepwiseFourLemma`, `Devissage`](19-StepwiseFourLemma-and-1-more.md) | definitions | 412–429 | — | — | ⬜ | *not described yet* |
| 20 | [`Comparison.devissage`](20-Comparison.devissage.md) | lemma | 432–456 | — | — | ⬜ | *not described yet* |
| 21 | [`instance : IsIso (proj p 0 0)`](21-instance-IsIso-proj-p-0-0.md) | instance | 459–464 | — | — | ⬜ | *not described yet* |
| 22 | [`cech_descent_step`](22-cech_descent_step.md) | theorem | 467–517 | — | — | ⬜ | *not described yet* |
| 23 | [`Devissage.allBijective_freeAb_range_of_cech`](23-Devissage.allBijective_freeAb_range_of_cech.md) | lemma | 520–530 | — | — | ⬜ | *not described yet* |
| 24 | [`IsCover`](24-IsCover.md) | def | 533–535 | — | — | ⬜ | *not described yet* |
| 25 | [`IsPointwiseSurjective.isCover`](25-IsPointwiseSurjective.isCover.md) | lemma | 538–544 | — | — | ⬜ | *not described yet* |
| 26 | [`IsCohomEquiv.of_bijective`](26-IsCohomEquiv.of_bijective.md) | lemma | 547–567 | — | — | ⬜ | *not described yet* |
| 27 | [`isPullback_iff`](27-isPullback_iff.md) | lemma | 570–586 | — | — | ⬜ | *not described yet* |
| 28 | [`isPullback_fibreProd`](28-isPullback_fibreProd.md) | lemma | 589–592 | — | — | ⬜ | *not described yet* |
| 29 | [`isPullback_cech`](29-isPullback_cech.md) | lemma | 595–615 | — | — | ⬜ | *not described yet* |
| 30 | [`Comparison.IsBijective`](30-Comparison.IsBijective.md) | def | 618–635 | — | — | ⬜ | *not described yet* |
| 31 | [`isCohomEquiv_iff_isBijective`](31-isCohomEquiv_iff_isBijective.md) | lemma | 638–642 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `H.push_bijective_of_isIso`, `pointMap_comp`](32-H.push_bijective_of_isIso-and-1-more.md) | theorems | 645–654 | — | — | ⬜ | *not described yet* |
| 33 | [`projective_and_eval_bijective`](33-projective_and_eval_bijective.md) | lemma | 657–666 | — | — | ⬜ | *not described yet* |
| 34 | [`pointMap_id_bijective_of_fullyFaithful`](34-pointMap_id_bijective_of_fullyFaithful.md) | lemma | 669–678 | — | — | ⬜ | *not described yet* |
| 35 | [`homOfValue`](35-homOfValue.md) | def | 681–690 | — | — | ⬜ | *not described yet* |
| 36 | [Short theorems: `IsBijective.trans_iff`, `IsBijective.trans`, `isBijective_iff_of_coeff_iso`, `homOfValue_app`](36-IsBijective.trans_iff-and-3-more.md) | theorems | 693–727 | — | — | ⬜ | *not described yet* |
| 37 | [`isBijective_reprBy_iff`](37-isBijective_reprBy_iff.md) | lemma | 730–751 | — | — | ⬜ | *not described yet* |
| 38 | [`isBijective_of_repr`](38-isBijective_of_repr.md) | lemma | 754–771 | — | — | ⬜ | *not described yet* |
| 39 | [`IsBijective.precomp_of_bijective`](39-IsBijective.precomp_of_bijective.md) | lemma | 774–793 | — | — | ⬜ | *not described yet* |
| 40 | [`bijectiveUpTo_of_cech_pred`](40-bijectiveUpTo_of_cech_pred.md) | lemma | 796–825 | — | — | ⬜ | *not described yet* |
| 41 | [`isBijective_of_fibres`](41-isBijective_of_fibres.md) | lemma | 828–895 | — | — | ⬜ | *not described yet* |
| 42 | [`IsUnivPoint`](42-IsUnivPoint.md) | structure | 898–913 | — | — | ⬜ | *not described yet* |
| 43 | [`HasUniversalPoints`](43-HasUniversalPoints.md) | def | 916–921 | — | — | ⬜ | *not described yet* |
| 44 | [`HasUniversalPoints.isBijective_of_isPullback`](44-HasUniversalPoints.isBijective_of_isPullback.md) | lemma | 924–947 | — | — | ⬜ | *not described yet* |
| 45 | [Short theorems: `HasUniversalPoints.isBijective`, `HasUniversalPoints.isBijective_subfunctor`](45-HasUniversalPoints.isBijective-and-1-more.md) | theorems | 950–965 | — | — | ⬜ | *not described yet* |
| 46 | [`HasUniversalPoints.isCohomEquiv_incl_iff`](46-HasUniversalPoints.isCohomEquiv_incl_iff.md) | lemma | 968–980 | — | — | ⬜ | *not described yet* |
| 47 | [`isBijective_of_adj`](47-isBijective_of_adj.md) | lemma | 983–1000 | — | — | ⬜ | *not described yet* |
| 48 | [`bijectiveUpTo_congr`](48-bijectiveUpTo_congr.md) | lemma | 1003–1010 | — | — | ⬜ | *not described yet* |
| 49 | [`isBijective_congr`](49-isBijective_congr.md) | lemma | 1013–1031 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/LongExactSequences.lean`](../../../General/Algebra/LongExactSequences.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Etale/DenseSubfunctors.lean`](../DenseSubfunctors.lean/README.md) · [`src/Lib/Cohomology/Hodge/CupProduct.lean`](../../Hodge/CupProduct.lean/README.md) · [`src/Lib/General/Algebra/CohomologyBaseChange.lean`](../../../General/Algebra/CohomologyBaseChange.lean/README.md)
<!-- /frag:index -->
