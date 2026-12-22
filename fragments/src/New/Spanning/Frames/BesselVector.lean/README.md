<!-- frag:readme file src/New/Spanning/Frames/BesselVector.lean -->
# `src/New/Spanning/Frames/BesselVector.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 756 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [BesselVector.lean](../../../../../../src/New/Spanning/Frames/BesselVector.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`IntegralPlace.extendedBesselChar`](02-IntegralPlace.extendedBesselChar.md) | def | 57–67 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `IntegralPlace.extendedBesselChar_eq_zero`, `IntegralPlace.exists_besselU_of_extendedBesselChar_ne_zero`, `IntegralPlace.norm_extendedBesselChar_le_one`](03-IntegralPlace.extendedBesselChar_eq_zero-and-2-more.md) | theorems | 70–91 | — | — | ⬜ | *not described yet* |
| 4 | [`IntegralPlace.extendedBesselChar_eq`](04-IntegralPlace.extendedBesselChar_eq.md) | lemma | 94–117 | — | — | ⬜ | *not described yet* |
| 5 | [`IntegralPlace.extendedBesselChar_besselS_mul`](05-IntegralPlace.extendedBesselChar_besselS_mul.md) | theorem | 120–150 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IntegralPlace.extendedBesselChar_mul_of_mem_unitaryLevel`, `IntegralPlace.extendedBesselChar_besselU_mul`](06-IntegralPlace.extendedBesselChar_mul_of_mem_unitar-and-1-more.md) | theorems | 153–167 | — | — | ⬜ | *not described yet* |
| 7 | [`IntegralPlace.continuous_extendedBesselChar`](07-IntegralPlace.continuous_extendedBesselChar.md) | theorem | 170–182 | — | — | ⬜ | *not described yet* |
| 8 | [`IntegralPlace.unitaryLevel_le_unitaryLevel_one`](08-IntegralPlace.unitaryLevel_le_unitaryLevel_one.md) | theorem | 185–193 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `PlaceData.IntermediateGroup`, `PlaceData.unipotentMass`, `PlaceData.massIntegral`](09-PlaceData.IntermediateGroup-and-2-more.md) | definitions | 196–215 | — | — | ⬜ | *not described yet* |
| 10 | [`PlaceData.IntermediateGroup.le_unitaryLevel_one`](10-PlaceData.IntermediateGroup.le_unitaryLevel_one.md) | theorem | 218–224 | — | — | ⬜ | *not described yet* |
| 11 | [`PlaceData.IntermediateGroup.Cosets`](11-PlaceData.IntermediateGroup.Cosets.md) | def | 227–230 | — | — | ⬜ | *not described yet* |
| 12 | [`instance : Fintype Z.Cosets`](12-instance-Fintype-Z.Cosets.md) | instance | 233–240 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `PlaceData.IntermediateGroup.massRatio`, `PlaceData.IntermediateGroup.besselVector`](13-PlaceData.IntermediateGroup.massRatio-and-1-more.md) | definitions | 243–253 | — | — | ⬜ | *not described yet* |
| 14 | [`PlaceData.unipotentMass_ne_zero_and_ne_top`](14-PlaceData.unipotentMass_ne_zero_and_ne_top.md) | lemma | 256–260 | — | — | ⬜ | *not described yet* |
| 15 | [`PlaceData.exists_mem_congruenceSubgroup_of_inner_ne_zero`](15-PlaceData.exists_mem_congruenceSubgroup_of_inner_ne_zero.md) | theorem | 263–284 | — | — | ⬜ | *not described yet* |
| 16 | [`PlaceData.IntermediateGroup.isOpen`](16-PlaceData.IntermediateGroup.isOpen.md) | theorem | 287–289 | — | — | ⬜ | *not described yet* |
| 17 | [`PlaceData.IntermediateGroup.exists_forall_mul_inv_mem_congruenceSubgroup_iff_eq`](17-PlaceData.IntermediateGroup.exists_forall_mul_inv_mem_congru.md) | theorem | 292–305 | — | — | ⬜ | *not described yet* |
| 18 | [`IntegralPlace.inv_modulus_eq_sqrt_genIndex_sq`](18-IntegralPlace.inv_modulus_eq_sqrt_genIndex_sq.md) | theorem | 308–312 | — | — | ⬜ | *not described yet* |
| 19 | [`IntegralPlace.exists_unit_leadingCoord_iff_mem_integers`](19-IntegralPlace.exists_unit_leadingCoord_iff_mem_integers.md) | theorem | 315–360 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `box_eq`, `groupMeasure_ne_top`](20-box_eq-and-1-more.md) | theorems | 363–379 | — | — | ⬜ | *not described yet* |
| 21 | [`massRatio_ne_zero_and_ne_top`](21-massRatio_ne_zero_and_ne_top.md) | theorem | 382–393 | — | — | ⬜ | *not described yet* |
| 22 | [`setLIntegral_congruenceSubgroup_integral_sq`](22-setLIntegral_congruenceSubgroup_integral_sq.md) | theorem | 396–417 | — | — | ⬜ | *not described yet* |
| 23 | [`isCut_besselVector`](23-isCut_besselVector.md) | theorem | 420–441 | — | — | ⬜ | *not described yet* |
| 24 | [`leadingMinor_mem_of_besselOrbitalIntegral_ne_zero`](24-leadingMinor_mem_of_besselOrbitalIntegral_ne_zero.md) | theorem | 444–455 | — | — | ⬜ | *not described yet* |
| 25 | [`unipotentMass_mul_inner_besselVector`](25-unipotentMass_mul_inner_besselVector.md) | theorem | 458–530 | — | — | ⬜ | *not described yet* |
| 26 | [`card_cosets_mul_groupMeasure`](26-card_cosets_mul_groupMeasure.md) | theorem | 533–547 | — | — | ⬜ | *not described yet* |
| 27 | [`ascConv_setOf_mul_mem_le_one`](27-ascConv_setOf_mul_mem_le_one.md) | theorem | 550–560 | — | — | ⬜ | *not described yet* |
| 28 | [`enorm_sq_besselVector_mul_unipotentMass`](28-enorm_sq_besselVector_mul_unipotentMass.md) | theorem | 563–596 | — | — | ⬜ | *not described yet* |
| 29 | [`enorm_sq_besselVector_mul_le_one`](29-enorm_sq_besselVector_mul_le_one.md) | theorem | 599–604 | — | — | ⬜ | *not described yet* |
| 30 | [`lintegral_enorm_sq_besselVector`](30-lintegral_enorm_sq_besselVector.md) | theorem | 607–626 | — | — | ⬜ | *not described yet* |
| 31 | [`lintegral_inner_besselVector_sq_mul_le`](31-lintegral_inner_besselVector_sq_mul_le.md) | theorem | 629–679 | — | — | ⬜ | *not described yet* |
| 32 | [`pairingNormSq_mul_le_massRatio`](32-pairingNormSq_mul_le_massRatio.md) | theorem | 682–711 | — | — | ⬜ | *not described yet* |
| 33 | [`enorm_integral_extendedBesselChar_eq_enorm_mul`](33-enorm_integral_extendedBesselChar_eq_enorm_mul.md) | theorem | 714–756 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Frames/Densities.lean`](../Densities.lean/README.md) · [`src/New/Spanning/Frames/StandardLevel.lean`](../StandardLevel.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/FiniteDepth.lean`](../FiniteDepth.lean/README.md) · [`src/New/Spanning/Frames/TopCorrelation.lean`](../TopCorrelation.lean/README.md) · [`src/New/Spanning/MainTerm/KloostermanSum.lean`](../../MainTerm/KloostermanSum.lean/README.md)
<!-- /frag:index -->
