<!-- frag:readme file src/Lib/General/Geometry/GaloisCovers.lean -->
# `src/Lib/General/Geometry/GaloisCovers.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 888 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [GaloisCovers.lean](../../../../../../src/Lib/General/Geometry/GaloisCovers.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_ringEquiv_extend`](02-New.exists_ringEquiv_extend.md) | lemma | 62–103 | — | — | ⬜ | *not described yet* |
| 3 | [`New.exists_ringHom_complex_extend`](03-New.exists_ringHom_complex_extend.md) | lemma | 106–134 | — | — | ⬜ | *not described yet* |
| 4 | [`New.exists_injective_mulChar`](04-New.exists_injective_mulChar.md) | theorem | 137–185 | — | — | ⬜ | *not described yet* |
| 5 | [`New.faithfulChar_injective`](05-New.faithfulChar_injective.md) | instance | 188–195 | — | — | ⬜ | *not described yet* |
| 6 | [`countable_sections`](06-countable_sections.md) | lemma | 198–226 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_countable_residue_point`](07-exists_countable_residue_point.md) | lemma | 229–247 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_mem_forall_ne_zero_of_analyticOnNhd`](08-exists_mem_forall_ne_zero_of_analyticOnNhd.md) | lemma | 250–269 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_mem_eventually_specializes`](09-exists_mem_eventually_specializes.md) | lemma | 272–310 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_generic_member`](10-exists_generic_member.md) | lemma | 313–336 | — | — | ⬜ | *not described yet* |
| 11 | [`ReducedClosure`](11-ReducedClosure.md) | structure | 339–367 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `instance (C : ReducedClosure F) : AlgebraicGeometry.IsReduc…`, `ReducedClosure.proj`](12-instance-C-ReducedClosure-F-AlgebraicGeometry.IsRe-and-1-more.md) | definitions | 370–385 | — | — | ⬜ | *not described yet* |
| 13 | [`ReducedClosure.point_comp_proj`](13-ReducedClosure.point_comp_proj.md) | lemma | 388–391 | — | — | ⬜ | *not described yet* |
| 14 | [`instance : Nonempty (ReducedClosure F)`](14-instance-Nonempty-ReducedClosure-F.md) | instance | 394–401 | — | — | ⬜ | *not described yet* |
| 15 | [`ReducedClosure.hom_ext`](15-ReducedClosure.hom_ext.md) | lemma | 404–408 | — | — | ⬜ | *not described yet* |
| 16 | [`ReducedClosure.exists_lift`](16-ReducedClosure.exists_lift.md) | lemma | 411–435 | — | — | ⬜ | *not described yet* |
| 17 | [`etale_of_simply_transitive`](17-etale_of_simply_transitive.md) | lemma | 438–505 | — | — | ⬜ | *not described yet* |
| 18 | [`isGaloisCovering_of_complex_points`](18-isGaloisCovering_of_complex_points.md) | lemma | 508–547 | — | — | ⬜ | *not described yet* |
| 19 | [`IsGaloisCovering.exists_apply_eq_of_apply_eq`](19-IsGaloisCovering.exists_apply_eq_of_apply_eq.md) | lemma | 550–570 | — | — | ⬜ | *not described yet* |
| 20 | [`IsGaloisCovering.finite_preimage_singleton`](20-IsGaloisCovering.finite_preimage_singleton.md) | lemma | 573–585 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_algHom_specMap_comp_eq`](21-exists_algHom_specMap_comp_eq.md) | lemma | 588–600 | — | — | ⬜ | *not described yet* |
| 22 | [`IsGaloisCovering.exists_simply_transitive_action`](22-IsGaloisCovering.exists_simply_transitive_action.md) | lemma | 603–645 | — | — | ⬜ | *not described yet* |
| 23 | [`algebraMap_pi_injective`](23-algebraMap_pi_injective.md) | lemma | 648–661 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_algebraMap_pi_eq`](24-exists_algebraMap_pi_eq.md) | lemma | 664–673 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_algebraMap_eq_of_isIntegral_of_smooth`](25-exists_algebraMap_eq_of_isIntegral_of_smooth.md) | lemma | 676–690 | — | — | ⬜ | *not described yet* |
| 26 | [`IsGaloisCovering.isNilpotent_of_forall_mem`](26-IsGaloisCovering.isNilpotent_of_forall_mem.md) | lemma | 693–722 | — | — | ⬜ | *not described yet* |
| 27 | [`mem_range_algebraMap_of_forall_apply_eq`](27-mem_range_algebraMap_of_forall_apply_eq.md) | lemma | 725–731 | — | — | ⬜ | *not described yet* |
| 28 | [`IsGaloisCovering.etale_of_isPullback`](28-IsGaloisCovering.etale_of_isPullback.md) | lemma | 734–797 | — | — | ⬜ | *not described yet* |
| 29 | [`isReduced_pullback_of_flat`](29-isReduced_pullback_of_flat.md) | lemma | 800–807 | — | — | ⬜ | *not described yet* |
| 30 | [`smoothOfRelativeDimension_pullback_snd_comp`](30-smoothOfRelativeDimension_pullback_snd_comp.md) | lemma | 810–822 | — | — | ⬜ | *not described yet* |
| 31 | [`IsGaloisCovering.smoothOfRelativeDimension_baseChange`](31-IsGaloisCovering.smoothOfRelativeDimension_baseChange.md) | lemma | 825–888 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/GeometricPoints.lean`](../GeometricPoints.lean/README.md) · [`src/Lib/LocalGL/Green/TauFunctions.lean`](../../../LocalGL/Green/TauFunctions.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../../Shimura/Uniformisation/HolomorphicFamilies.lean/README.md)

**Used by files:** [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../NumberTheory/PadicLimitsValuation.lean/README.md) · [`src/Lib/LocalGL/Green/LabelCharacters.lean`](../../../LocalGL/Green/LabelCharacters.lean/README.md) · [`src/Lib/Shimura/IntegralModel/UniversalFamily.lean`](../../../Shimura/IntegralModel/UniversalFamily.lean/README.md)
<!-- /frag:index -->
