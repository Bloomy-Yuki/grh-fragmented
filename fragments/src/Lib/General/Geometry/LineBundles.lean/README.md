<!-- frag:readme file src/Lib/General/Geometry/LineBundles.lean -->
# `src/Lib/General/Geometry/LineBundles.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1119 · **Fragments:** 50 · **Reviewed:** 0/50 · **Source:** [LineBundles.lean](../../../../../../src/Lib/General/Geometry/LineBundles.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `specMap`, `LandsIn`, `PointFn`](02-specMap-and-2-more.md) | definitions | 50–64 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `landsIn_inf`, `landsIn_top`, `landsIn_preimage`, `LandsIn.comp`](03-landsIn_inf-and-3-more.md) | theorems | 67–83 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `PointFn.IsRegularOn`, `PointFn.evalSection`](04-PointFn.IsRegularOn-and-1-more.md) | definitions | 86–95 | — | — | ⬜ | *not described yet* |
| 5 | [`PointFn.ofSection`](05-PointFn.ofSection.md) | def | 98–105 | — | — | ⬜ | *not described yet* |
| 6 | [`LineBundle`](06-LineBundle.md) | structure | 108–132 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `PointFn.pull`, `instance : Algebra R (PointFn X)`, `pull`, `one`, `inv`, `mul`, `IsSection`, `IsFrame`, `IsIsomorphic`](07-PointFn.pull-and-8-more.md) | definitions | 135–204 | — | — | ⬜ | *not described yet* |
| 8 | [`H0`](08-H0.md) | def | 207–221 | — | — | ⬜ | *not described yet* |
| 9 | [`mem_H0`](09-mem_H0.md) | lemma | 224–235 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `LandsIn.mono`, `landsIn_iff_mem`, `exists_landsIn_of_isOpenCover`, `LineBundle.isOpenCover`, `LineBundle.exists_landsIn`, `landsIn_fromSpec`, `landsIn_opensRange`, `landsIn_comp_incl`, `landsIn_iInf`, `isOpenCover_top`](10-LandsIn.mono-and-9-more.md) | theorems | 238–309 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `isOpenCover_preimage`, `isOpenCover_inf`, `hom_ext_of_isOpenCover`, `hom_ext_of_points`, `hom_ext_of_cover`](11-isOpenCover_preimage-and-4-more.md) | theorems | 312–342 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_hom_of_cover`](12-exists_hom_of_cover.md) | lemma | 345–383 | — | — | ⬜ | *not described yet* |
| 13 | [`le_of_cover`](13-le_of_cover.md) | lemma | 386–394 | — | — | ⬜ | *not described yet* |
| 14 | [`instance [EffectiveEpi p] [QuasiCompact p] : IsSchemeTheore…`](14-instance-EffectiveEpi-p-QuasiCompact-p-IsSchemeTheore.md) | instance | 397–404 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `ofSection_eq`, `ofSection_eq_zero`](15-ofSection_eq-and-1-more.md) | theorems | 407–416 | — | — | ⬜ | *not described yet* |
| 16 | [`ofSection_appLE`](16-ofSection_appLE.md) | lemma | 419–427 | — | — | ⬜ | *not described yet* |
| 17 | [`isRegularOn_ofSection`](17-isRegularOn_ofSection.md) | lemma | 430–435 | — | — | ⬜ | *not described yet* |
| 18 | [`ofSection_map`](18-ofSection_map.md) | lemma | 438–446 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `landsIn_fromSpecStalk`, `map_evalSection_fromSpec`, `point_eq_of_ofSection_eq`](19-landsIn_fromSpecStalk-and-2-more.md) | theorems | 449–467 | — | — | ⬜ | *not described yet* |
| 20 | [`ofSection_map_fromSpec`](20-ofSection_map_fromSpec.md) | lemma | 470–478 | — | — | ⬜ | *not described yet* |
| 21 | [`ofSection_fromSpecStalk`](21-ofSection_fromSpecStalk.md) | lemma | 481–490 | — | — | ⬜ | *not described yet* |
| 22 | [`landsIn_basicOpen`](22-landsIn_basicOpen.md) | lemma | 493–506 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `ofSection_appTop`, `ofSection_ΓSpecIso_inv`, `ofSection_topIso_hom`](23-ofSection_appTop-and-2-more.md) | theorems | 509–529 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_ofSection_glue`](24-exists_ofSection_glue.md) | lemma | 532–584 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `exists_ofSection`, `pull`, `mono`, `mul`](25-exists_ofSection-and-3-more.md) | theorems | 587–612 | — | — | ⬜ | *not described yet* |
| 26 | [`ext_of_dominant_of_isOpenCover`](26-ext_of_dominant_of_isOpenCover.md) | lemma | 615–638 | — | — | ⬜ | *not described yet* |
| 27 | [`ext_of_dominant`](27-ext_of_dominant.md) | lemma | 641–655 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `transition_mul_transition`, `isUnit_transition`, `pull_comp`, `pull_id`](28-transition_mul_transition-and-3-more.md) | theorems | 658–694 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_isSection_eq_mul`](29-exists_isSection_eq_mul.md) | lemma | 697–752 | — | — | ⬜ | *not described yet* |
| 30 | [`IsSection.isFrame_of_eq_mul`](30-IsSection.isFrame_of_eq_mul.md) | lemma | 755–779 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_section_mul`](31-exists_section_mul.md) | lemma | 782–799 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_isFrame_of_fpqc`](32-exists_isFrame_of_fpqc.md) | lemma | 802–818 | — | — | ⬜ | *not described yet* |
| 33 | [`IsIsomorphic.refl`](33-IsIsomorphic.refl.md) | lemma | 821–834 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `IsIsomorphic.exists_isFrame`, `IsSection.pull`, `IsFrame.pull`](34-IsIsomorphic.exists_isFrame-and-2-more.md) | theorems | 837–855 | — | — | ⬜ | *not described yet* |
| 35 | [`IsFrame.inv`](35-IsFrame.inv.md) | lemma | 858–875 | — | — | ⬜ | *not described yet* |
| 36 | [`IsFrame.mul`](36-IsFrame.mul.md) | lemma | 878–891 | — | — | ⬜ | *not described yet* |
| 37 | [`IsFrame.comp_of_le`](37-IsFrame.comp_of_le.md) | lemma | 894–907 | — | — | ⬜ | *not described yet* |
| 38 | [`IsIsomorphic.mul`](38-IsIsomorphic.mul.md) | lemma | 910–922 | — | — | ⬜ | *not described yet* |
| 39 | [`IsFrame.exists_eq_mul`](39-IsFrame.exists_eq_mul.md) | lemma | 925–950 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `LineBundle.IsIsomorphic.symm`, `LineBundle.IsIsomorphic.trans`](40-LineBundle.IsIsomorphic.symm-and-1-more.md) | theorems | 953–967 | — | — | ⬜ | *not described yet* |
| 41 | [`Pic`](41-Pic.md) | def | 970–980 | — | — | ⬜ | *not described yet* |
| 42 | [`LineBundle.picClass`](42-LineBundle.picClass.md) | def | 983–984 | — | — | ⬜ | *not described yet* |
| 43 | [`LineBundle.picClass_eq_iff`](43-LineBundle.picClass_eq_iff.md) | lemma | 987–988 | — | — | ⬜ | *not described yet* |
| 44 | [`LineBundle.picClass_eq_of_le`](44-LineBundle.picClass_eq_of_le.md) | lemma | 991–1006 | — | — | ⬜ | *not described yet* |
| 45 | [Short theorems: `LineBundle.picClass_mul_assoc`, `LineBundle.picClass_mul_comm`, `LineBundle.picClass_mul_one`, `LineBundle.picClass_mul_inv`](45-LineBundle.picClass_mul_assoc-and-3-more.md) | theorems | 1009–1030 | — | — | ⬜ | *not described yet* |
| 46 | [Short definitions: `instance : Add (Pic X)`, `instance : Neg (Pic X)`, `instance : Zero (Pic X)`, `instance : AddCommGroup (Pic X)`](46-instance-Add-Pic-X-and-3-more.md) | definitions | 1033–1053 | — | — | ⬜ | *not described yet* |
| 47 | [Short theorems: `LineBundle.picClass_mul`, `LineBundle.picClass_one`, `Pic.exists_picClass_eq`, `LineBundle.exists_isFrame_of_picClass_eq_zero`](47-LineBundle.picClass_mul-and-3-more.md) | theorems | 1056–1072 | — | — | ⬜ | *not described yet* |
| 48 | [`pull`](48-pull.md) | def | 1075–1082 | — | — | ⬜ | *not described yet* |
| 49 | [Short theorems: `pull_picClass`, `pull_comp`, `pull_id`](49-pull_picClass-and-2-more.md) | theorems | 1085–1098 | — | — | ⬜ | *not described yet* |
| 50 | [`eq_zero_of_isLocalRing`](50-eq_zero_of_isLocalRing.md) | lemma | 1101–1119 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Base.lean`](../../../Base.lean/README.md)

**Used by files:** [`src/Lib/General/Geometry/ProjectiveSpace.lean`](../ProjectiveSpace.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Basic.lean`](../../../Shimura/AbelianScheme/Basic.lean/README.md)
<!-- /frag:index -->
