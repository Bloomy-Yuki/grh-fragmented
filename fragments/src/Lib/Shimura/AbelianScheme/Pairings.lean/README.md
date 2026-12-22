<!-- frag:readme file src/Lib/Shimura/AbelianScheme/Pairings.lean -->
# `src/Lib/Shimura/AbelianScheme/Pairings.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 416 · **Fragments:** 16 · **Reviewed:** 0/16 · **Source:** [Pairings.lean](../../../../../../src/Lib/Shimura/AbelianScheme/Pairings.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`Variety.locallyQuasiFinite_of_pull_picClass`](02-Variety.locallyQuasiFinite_of_pull_picClass.md) | lemma | 52–114 | — | — | ⬜ | *not described yet* |
| 3 | [`Pic.ParallelogramLaw.pairing_add_add_pairing_sub`](03-Pic.ParallelogramLaw.pairing_add_add_pairing_sub.md) | lemma | 117–127 | — | — | ⬜ | *not described yet* |
| 4 | [`Pic.ParallelogramLaw.pairing_nsmul_left`](04-Pic.ParallelogramLaw.pairing_nsmul_left.md) | lemma | 130–142 | — | — | ⬜ | *not described yet* |
| 5 | [`Pic.ParallelogramLaw.nsmul_pairing_eq_pairing_nsmul`](05-Pic.ParallelogramLaw.nsmul_pairing_eq_pairing_nsmul.md) | lemma | 145–151 | — | — | ⬜ | *not described yet* |
| 6 | [`isGroupBaseChange_counit`](06-isGroupBaseChange_counit.md) | lemma | 154–175 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `pairing_comm`, `pairing_comp`](07-pairing_comm-and-1-more.md) | theorems | 178–187 | — | — | ⬜ | *not described yet* |
| 8 | [`instance [IsProper A.hom] [IsProper B.hom] : IsProper (A ⊗…`](08-instance-IsProper-A.hom-IsProper-B.hom-IsProper-A.md) | instance | 190–192 | — | — | ⬜ | *not described yet* |
| 9 | [`instance [i : IsAbelianScheme B] : IsAbelianScheme (pullbac…`](09-instance-i-IsAbelianScheme-B-IsAbelianScheme-pullbac.md) | instance | 195–204 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `atPoint_toUnit_comp_eq_zero`, `atPoint_zero`](10-atPoint_toUnit_comp_eq_zero-and-1-more.md) | theorems | 207–220 | — | — | ⬜ | *not described yet* |
| 11 | [`pull_nsmul_eq_sq_smul`](11-pull_nsmul_eq_sq_smul.md) | lemma | 223–244 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Variety.lift_left_comp_whiskerRight_left`](12-New.Variety.lift_left_comp_whiskerRight_left.md) | lemma | 247–273 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Variety.exists_eq_lift_of_comp_whiskerRight_eq`](13-New.Variety.exists_eq_lift_of_comp_whiskerRight_eq.md) | lemma | 276–297 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Variety.exists_apply_lift_eq_mul_of_isFrame`](14-New.Variety.exists_apply_lift_eq_mul_of_isFrame.md) | lemma | 300–338 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Variety.eq_pull_zero_section`](15-New.Variety.eq_pull_zero_section.md) | lemma | 341–391 | — | — | ⬜ | *not described yet* |
| 16 | [`New.Variety.pairing_eq_of_fpqc_cover`](16-New.Variety.pairing_eq_of_fpqc_cover.md) | lemma | 394–416 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/Defs.lean`](../../../Adelic/Unitary/Defs.lean/README.md) · [`src/Lib/Cohomology/Etale/Basic.lean`](../../../Cohomology/Etale/Basic.lean/README.md) · [`src/Lib/General/Geometry/ProjectiveSpace.lean`](../../../General/Geometry/ProjectiveSpace.lean/README.md) · [`src/Lib/General/NumberTheory/EmbeddingsAndDifferent.lean`](../../../General/NumberTheory/EmbeddingsAndDifferent.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Basic.lean`](../Basic.lean/README.md)

**Used by files:** [`src/Lib/Shimura/ThetaGroup.lean`](../../ThetaGroup.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AppellHumbert.lean`](../../Uniformisation/AppellHumbert.lean/README.md)
<!-- /frag:index -->
