<!-- frag:readme file src/Lib/Shimura/CongruenceRelation/KernelReduction.lean -->
# `src/Lib/Shimura/CongruenceRelation/KernelReduction.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 929 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [KernelReduction.lean](../../../../../../src/Lib/Shimura/CongruenceRelation/KernelReduction.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`point_snd_eq_zero_of_section`](02-point_snd_eq_zero_of_section.md) | lemma | 66–95 | — | — | ⬜ | *not described yet* |
| 3 | [`cartier`](03-cartier.md) | lemma | 98–155 | — | — | ⬜ | *not described yet* |
| 4 | [`ker_factors_of_points`](04-ker_factors_of_points.md) | lemma | 158–198 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Variety.ringChar_prime_and_exists_isCoprime_of_isGoodAt_ker`](05-New.Variety.ringChar_prime_and_exists_isCoprime_of_isGoodAt_.md) | lemma | 201–251 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `placeTorsion`, `placeTorsionMap`](06-placeTorsion-and-1-more.md) | definitions | 254–301 | — | — | ⬜ | *not described yet* |
| 7 | [`placeTorsionMap_comp`](07-placeTorsionMap_comp.md) | lemma | 304–308 | — | — | ⬜ | *not described yet* |
| 8 | [`ker_factors_of_torsionPoint`](08-ker_factors_of_torsionPoint.md) | lemma | 311–343 | — | — | ⬜ | *not described yet* |
| 9 | [`IsLieLine`](09-IsLieLine.md) | structure | 346–364 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_isLieLine`](10-exists_isLieLine.md) | lemma | 367–427 | — | — | ⬜ | *not described yet* |
| 11 | [`IsLieLine.exists_detects_tangent`](11-IsLieLine.exists_detects_tangent.md) | lemma | 430–489 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_detecting_tangent_vectors`](12-exists_detecting_tangent_vectors.md) | lemma | 492–510 | — | — | ⬜ | *not described yet* |
| 13 | [`VanishesAlong`](13-VanishesAlong.md) | def | 513–518 | — | — | ⬜ | *not described yet* |
| 14 | [`vanishesAlong_iff`](14-vanishesAlong_iff.md) | lemma | 521–527 | — | — | ⬜ | *not described yet* |
| 15 | [`sectionCount`](15-sectionCount.md) | def | 530–535 | — | — | ⬜ | *not described yet* |
| 16 | [`IsLocalEquation`](16-IsLocalEquation.md) | structure | 538–554 | — | — | ⬜ | *not described yet* |
| 17 | [`pow_card_dvd_of_sections`](17-pow_card_dvd_of_sections.md) | lemma | 557–601 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_dvd_pow_card_of_sections`](18-exists_dvd_pow_card_of_sections.md) | lemma | 604–631 | — | — | ⬜ | *not described yet* |
| 19 | [`map_eq_zero_of_vanishesAlong_of_sections`](19-map_eq_zero_of_vanishesAlong_of_sections.md) | lemma | 634–671 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_spec_map_comp_eq_torsionPoint_of_smul_eq_zero`](20-exists_spec_map_comp_eq_torsionPoint_of_smul_eq_zero.md) | lemma | 674–686 | — | — | ⬜ | *not described yet* |
| 21 | [`vanishesAlong_of_map_pow_card_eq_zero`](21-vanishesAlong_of_map_pow_card_eq_zero.md) | lemma | 689–722 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_isLocalEquation_pow_sectionCount`](22-exists_isLocalEquation_pow_sectionCount.md) | lemma | 725–799 | — | — | ⬜ | *not described yet* |
| 23 | [`torsionReduction`](23-torsionReduction.md) | def | 802–812 | — | — | ⬜ | *not described yet* |
| 24 | [`torsionReduction_eq_iff`](24-torsionReduction_eq_iff.md) | lemma | 815–824 | — | — | ⬜ | *not described yet* |
| 25 | [`smul_mem_torsionBySet_of_comp_smul_eq_zero`](25-smul_mem_torsionBySet_of_comp_smul_eq_zero.md) | lemma | 827–840 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_param_pow_card_eq_zero`](26-exists_param_pow_card_eq_zero.md) | lemma | 843–929 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/HeckeTower/Model.lean`](../../HeckeTower/Model.lean/README.md)

**Used by files:** [`src/Lib/Shimura/CongruenceRelation/HeckeNeighbours.lean`](../HeckeNeighbours.lean/README.md) · [`src/Lib/Shimura/Deformation/TangentCount.lean`](../../Deformation/TangentCount.lean/README.md)
<!-- /frag:index -->
