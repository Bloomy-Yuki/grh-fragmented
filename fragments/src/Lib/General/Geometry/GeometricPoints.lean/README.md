<!-- frag:readme file src/Lib/General/Geometry/GeometricPoints.lean -->
# `src/Lib/General/Geometry/GeometricPoints.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 528 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [GeometricPoints.lean](../../../../../../src/Lib/General/Geometry/GeometricPoints.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_section_mem`](02-exists_section_mem.md) | lemma | 57–69 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_point_mem`](03-exists_point_mem.md) | lemma | 72–80 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_point_over`](04-exists_point_over.md) | lemma | 83–92 | — | — | ⬜ | *not described yet* |
| 5 | [`IsDenseFamily.of_fibres`](05-IsDenseFamily.of_fibres.md) | lemma | 95–112 | — | — | ⬜ | *not described yet* |
| 6 | [`AddObj.property_of_isOpenImmersion`](06-AddObj.property_of_isOpenImmersion.md) | lemma | 115–148 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_isStandardSmoothOfRelativeDimension`](07-exists_isStandardSmoothOfRelativeDimension.md) | lemma | 151–156 | — | — | ⬜ | *not described yet* |
| 8 | [`smoothOfRelativeDimension_fromSpec_comp`](08-smoothOfRelativeDimension_fromSpec_comp.md) | lemma | 159–170 | — | — | ⬜ | *not described yet* |
| 9 | [`AddObj.smoothOfRelativeDimension_of_fibres`](09-AddObj.smoothOfRelativeDimension_of_fibres.md) | lemma | 173–212 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `isReduced_of_algebra_etale`, `isReduced_of_etale`](10-isReduced_of_algebra_etale-and-1-more.md) | theorems | 215–244 | — | — | ⬜ | *not described yet* |
| 11 | [`instance {X Y : Scheme.{0}} (s : X ⟶ Y) [hs : Smooth s] : G…`](11-instance-X-Y-Scheme.-0-s-X-Y-hs-Smooth-s-G.md) | instance | 247–262 | — | — | ⬜ | *not described yet* |
| 12 | [`instance {k : Type} [Field k] [IsAlgClosed k] (A : Over (Sp…`](12-instance-k-Type-Field-k-IsAlgClosed-k-A-Over-Sp.md) | instance | 265–310 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Variety.AllSpecializeTo`](13-New.Variety.AllSpecializeTo.md) | def | 313–329 | — | — | ⬜ | *not described yet* |
| 14 | [`instance {Z : Scheme} (s : Z) : Flat (fromSpecStalk Z s)`](14-instance-Z-Scheme-s-Z-Flat-fromSpecStalk-Z-s.md) | instance | 332–342 | — | — | ⬜ | *not described yet* |
| 15 | [`New.stalkMap_injective_of_flat`](15-New.stalkMap_injective_of_flat.md) | lemma | 345–355 | — | — | ⬜ | *not described yet* |
| 16 | [`eventually_specializes_of_finite`](16-eventually_specializes_of_finite.md) | lemma | 358–375 | — | — | ⬜ | *not described yet* |
| 17 | [`isSeparatingFamily_stalk`](17-isSeparatingFamily_stalk.md) | lemma | 378–420 | — | — | ⬜ | *not described yet* |
| 18 | [`stalk_eq_zero_of_forall_factor`](18-stalk_eq_zero_of_forall_factor.md) | lemma | 423–443 | — | — | ⬜ | *not described yet* |
| 19 | [`stalk_eq_zero_of_dense`](19-stalk_eq_zero_of_dense.md) | lemma | 446–454 | — | — | ⬜ | *not described yet* |
| 20 | [`dense_smoothLocus_of_isDenseFamily`](20-dense_smoothLocus_of_isDenseFamily.md) | lemma | 457–482 | — | — | ⬜ | *not described yet* |
| 21 | [`IsSeparatingFamily.prod`](21-IsSeparatingFamily.prod.md) | lemma | 485–528 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/Basic.lean`](../../../Cohomology/Etale/Basic.lean/README.md) · [`src/Lib/General/Geometry/DenseComplexPoints.lean`](../DenseComplexPoints.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Basic.lean`](../../../Shimura/AbelianScheme/Basic.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Etale/ProperFunctors.lean`](../../../Cohomology/Etale/ProperFunctors.lean/README.md) · [`src/Lib/General/Geometry/GaloisCovers.lean`](../GaloisCovers.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/IsogenyFlatness.lean`](../../../Shimura/AbelianScheme/IsogenyFlatness.lean/README.md) · [`src/Lib/Shimura/ArcExtension.lean`](../../../Shimura/ArcExtension.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/FlatClosure.lean`](../../../Shimura/ThetaModuli/FlatClosure.lean/README.md) · [`src/Lib/Shimura/Uniformisation/LieExponential.lean`](../../../Shimura/Uniformisation/LieExponential.lean/README.md)
<!-- /frag:index -->
