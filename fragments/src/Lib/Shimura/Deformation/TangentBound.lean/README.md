<!-- frag:readme file src/Lib/Shimura/Deformation/TangentBound.lean -->
# `src/Lib/Shimura/Deformation/TangentBound.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 892 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [TangentBound.lean](../../../../../../src/Lib/Shimura/Deformation/TangentBound.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [`AgreeModEps`](02-AgreeModEps.md) | def | 71–82 | — | — | ⬜ | *not described yet* |
| 3 | [`IsReductionModEps`](03-IsReductionModEps.md) | structure | 85–98 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_isReductionModEps`](04-exists_isReductionModEps.md) | lemma | 101–125 | — | — | ⬜ | *not described yet* |
| 5 | [`AgreeModEps.ringChar_smul_and_smul_eq_zero`](05-AgreeModEps.ringChar_smul_and_smul_eq_zero.md) | lemma | 128–171 | — | — | ⬜ | *not described yet* |
| 6 | [`drinfeld_lift`](06-drinfeld_lift.md) | lemma | 174–250 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : Module.Finite k k[ε]`](07-instance-Module.Finite-k-k.md) | instance | 253–272 | — | — | ⬜ | *not described yet* |
| 8 | [`isLinear_and_pairing_eq_of_reduction`](08-isLinear_and_pairing_eq_of_reduction.md) | lemma | 275–342 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_isAdditive_schemeMap_comp_eq_smul`](09-exists_isAdditive_schemeMap_comp_eq_smul.md) | lemma | 345–434 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `instance : CommRing (TrivSqZeroExt C (M →ₗ[k] C))`, `instance : IsLocalRing (TrivSqZeroExt k (M →ₗ[k] k))`](10-instance-CommRing-TrivSqZeroExt-C-M-l-k-C-and-1-more.md) | definitions | 437–464 | — | — | ⬜ | *not described yet* |
| 11 | [`sqZeroMap`](11-sqZeroMap.md) | def | 467–477 | — | — | ⬜ | *not described yet* |
| 12 | [`toSqZeroSpec`](12-toSqZeroSpec.md) | def | 480–487 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_point_lift`](13-exists_point_lift.md) | lemma | 490–505 | — | — | ⬜ | *not described yet* |
| 14 | [`sqZeroSpecMap`](14-sqZeroSpecMap.md) | def | 508–514 | — | — | ⬜ | *not described yet* |
| 15 | [`sqZeroSpecMap_point_lift`](15-sqZeroSpecMap_point_lift.md) | lemma | 517–529 | — | — | ⬜ | *not described yet* |
| 16 | [`isInfinitesimal_of_comp_eq_zero`](16-isInfinitesimal_of_comp_eq_zero.md) | lemma | 532–539 | — | — | ⬜ | *not described yet* |
| 17 | [`eq_of_lift_star_sub`](17-eq_of_lift_star_sub.md) | lemma | 542–630 | — | — | ⬜ | *not described yet* |
| 18 | [`TangentBoundData`](18-TangentBoundData.md) | structure | 633–702 | — | — | ⬜ | *not described yet* |
| 19 | [`eq_zero_of_forall_snd_logarithm_eq_zero`](19-eq_zero_of_forall_snd_logarithm_eq_zero.md) | lemma | 705–792 | — | — | ⬜ | *not described yet* |
| 20 | [`_root_.New.Variety.finrank_tangent_le_card_index_sub_one`](20-_root_.New.Variety.finrank_tangent_le_card_index_sub_one.md) | lemma | 795–892 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/SerreTheorem.lean`](../../../General/Geometry/SerreTheorem.lean/README.md) · [`src/Lib/Shimura/Deformation/TangentCount.lean`](../TangentCount.lean/README.md)

**Used by files:** [`src/Lib/Shimura/ThetaModuli/UniversalFamily.lean`](../../ThetaModuli/UniversalFamily.lean/README.md)
<!-- /frag:index -->
