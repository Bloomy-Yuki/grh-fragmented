<!-- frag:readme file src/Lib/Cohomology/ProjectiveLine/ChernClass.lean -->
# `src/Lib/Cohomology/ProjectiveLine/ChernClass.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1175 · **Fragments:** 61 · **Reviewed:** 0/61 · **Source:** [ChernClass.lean](../../../../../../src/Lib/Cohomology/ProjectiveLine/ChernClass.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–45 | — | — | ⬜ | *not described yet* |
| 2 | [`AddMonoidHom.nsmul_comp_mulRight_inv_natCast`](02-AddMonoidHom.nsmul_comp_mulRight_inv_natCast.md) | theorem | 48–53 | — | — | ⬜ | *not described yet* |
| 3 | [`kummerSeq`](03-kummerSeq.md) | abbrev | 56–86 | — | — | ⬜ | *not described yet* |
| 4 | [`tateModule`](04-tateModule.md) | abbrev | 89–94 | — | — | ⬜ | *not described yet* |
| 5 | [`instance : HasFlatValues (tateModule g)`](05-instance-HasFlatValues-tateModule-g.md) | instance | 97–103 | — | — | ⬜ | *not described yet* |
| 6 | [`shortExact_kummerSeq`](06-shortExact_kummerSeq.md) | lemma | 106–116 | — | — | ⬜ | *not described yet* |
| 7 | [`compatibleRootsOfUnity`](07-compatibleRootsOfUnity.md) | def | 119–140 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `compatibleRootsOfUnity_ofAdd_one`, `isRoot_cyclotomic_compatibleRootsOfUnity`](08-compatibleRootsOfUnity_ofAdd_one-and-1-more.md) | theorems | 143–151 | — | — | ⬜ | *not described yet* |
| 9 | [`tateGen`](09-tateGen.md) | def | 154–173 | — | — | ⬜ | *not described yet* |
| 10 | [`tateModule_apply_inv_mem_rootsOfUnity`](10-tateModule_apply_inv_mem_rootsOfUnity.md) | lemma | 176–194 | — | — | ⬜ | *not described yet* |
| 11 | [`tateRoot`](11-tateRoot.md) | def | 197–202 | — | — | ⬜ | *not described yet* |
| 12 | [`isPrimitiveRoot_tateRoot_tateGen`](12-isPrimitiveRoot_tateRoot_tateGen.md) | lemma | 205–222 | — | — | ⬜ | *not described yet* |
| 13 | [`isCohomEquiv_tensorPoint_tateGen`](13-isCohomEquiv_tensorPoint_tateGen.md) | lemma | 225–304 | — | — | ⬜ | *not described yet* |
| 14 | [`TorsionCoeff.tateAction`](14-TorsionCoeff.tateAction.md) | def | 307–316 | — | — | ⬜ | *not described yet* |
| 15 | [`TorsionCoeff.pullbackAlong_tensorPoint_tateAction`](15-TorsionCoeff.pullbackAlong_tensorPoint_tateAction.md) | lemma | 319–328 | — | — | ⬜ | *not described yet* |
| 16 | [`TorsionCoeff.pullbackAlong_tensorPoint_comp_tateAction`](16-TorsionCoeff.pullbackAlong_tensorPoint_comp_tateAction.md) | lemma | 331–347 | — | — | ⬜ | *not described yet* |
| 17 | [`TorsionCoeff.tateAction_comm`](17-TorsionCoeff.tateAction_comm.md) | lemma | 350–380 | — | — | ⬜ | *not described yet* |
| 18 | [`TorsionCoeff.mulClass`](18-TorsionCoeff.mulClass.md) | def | 383–389 | — | — | ⬜ | *not described yet* |
| 19 | [`TorsionCoeff.mulClass_apply`](19-TorsionCoeff.mulClass_apply.md) | lemma | 392–396 | — | — | ⬜ | *not described yet* |
| 20 | [`TorsionCoeff.mulClass_naturality`](20-TorsionCoeff.mulClass_naturality.md) | lemma | 399–438 | — | — | ⬜ | *not described yet* |
| 21 | [`Theory.mulClass_congr_of_eq_on_zeros`](21-Theory.mulClass_congr_of_eq_on_zeros.md) | lemma | 441–531 | — | — | ⬜ | *not described yet* |
| 22 | [`projLineSetoid`](22-projLineSetoid.md) | def | 534–565 | — | — | ⬜ | *not described yet* |
| 23 | [`projLine`](23-projLine.md) | def | 568–583 | — | — | ⬜ | *not described yet* |
| 24 | [Short definitions: `projLinePow`, `testOfPoint`, `projLineAlong`, `unimodularRow`](24-projLinePow-and-3-more.md) | definitions | 586–608 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_unit_smul_unimodularRow`](25-exists_unit_smul_unimodularRow.md) | lemma | 611–629 | — | — | ⬜ | *not described yet* |
| 26 | [`eq_and_eq_of_smul_unimodularRow_eq`](26-eq_and_eq_of_smul_unimodularRow_eq.md) | lemma | 632–651 | — | — | ⬜ | *not described yet* |
| 27 | [`rowUnit`](27-rowUnit.md) | def | 654–657 | — | — | ⬜ | *not described yet* |
| 28 | [`map_eq_mk_map_out`](28-map_eq_mk_map_out.md) | lemma | 660–663 | — | — | ⬜ | *not described yet* |
| 29 | [`unimodularRow_map`](29-unimodularRow_map.md) | lemma | 666–676 | — | — | ⬜ | *not described yet* |
| 30 | [`add_rowUnit_eq`](30-add_rowUnit_eq.md) | lemma | 679–692 | — | — | ⬜ | *not described yet* |
| 31 | [`affinePt`](31-affinePt.md) | def | 695–696 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `map_affinePt`, `isUnit_unimodularRow_affinePt_iff`, `affinePt_injective`](32-map_affinePt-and-2-more.md) | theorems | 699–714 | — | — | ⬜ | *not described yet* |
| 33 | [`affinePt_eq_map`](33-affinePt_eq_map.md) | lemma | 717–728 | — | — | ⬜ | *not described yet* |
| 34 | [`isUnit_fst_unimodularRow_map`](34-isUnit_fst_unimodularRow_map.md) | lemma | 731–738 | — | — | ⬜ | *not described yet* |
| 35 | [Short definitions: `affineChart`, `basePt`](35-affineChart-and-1-more.md) | definitions | 741–750 | — | — | ⬜ | *not described yet* |
| 36 | [`cocycle`](36-cocycle.md) | def | 753–763 | — | — | ⬜ | *not described yet* |
| 37 | [`rowDet`](37-rowDet.md) | def | 766–769 | — | — | ⬜ | *not described yet* |
| 38 | [`map_rowDet`](38-map_rowDet.md) | lemma | 772–790 | — | — | ⬜ | *not described yet* |
| 39 | [`eq_iff_unimodularRow_fst_mul_snd_eq`](39-eq_iff_unimodularRow_fst_mul_snd_eq.md) | lemma | 793–801 | — | — | ⬜ | *not described yet* |
| 40 | [Short definitions: `etaClass`, `TorsionCoeff.etaTensor`](40-etaClass-and-1-more.md) | definitions | 804–824 | — | — | ⬜ | *not described yet* |
| 41 | [`TorsionCoeff.isTensorClass_etaTensor`](41-TorsionCoeff.isTensorClass_etaTensor.md) | lemma | 827–831 | — | — | ⬜ | *not described yet* |
| 42 | [`etaTensorClass`](42-etaTensorClass.md) | def | 834–841 | — | — | ⬜ | *not described yet* |
| 43 | [Short theorems: `etaTensorClass_naturality`, `map_restrictAlong_etaTensorClass`](43-etaTensorClass_naturality-and-1-more.md) | theorems | 844–865 | — | — | ⬜ | *not described yet* |
| 44 | [`freeAbSectionMap`](44-freeAbSectionMap.md) | abbrev | 868–870 | — | — | ⬜ | *not described yet* |
| 45 | [`map_restrictAlong_etaClass`](45-map_restrictAlong_etaClass.md) | lemma | 873–881 | — | — | ⬜ | *not described yet* |
| 46 | [`etaTensorClass_of_hasFlatValues`](46-etaTensorClass_of_hasFlatValues.md) | lemma | 884–893 | — | — | ⬜ | *not described yet* |
| 47 | [`map_etaClass_eq_zero_of_coboundary`](47-map_etaClass_eq_zero_of_coboundary.md) | lemma | 896–919 | — | — | ⬜ | *not described yet* |
| 48 | [`pullbackAlong_etaClass_eq_zero_of_isUnit`](48-pullbackAlong_etaClass_eq_zero_of_isUnit.md) | lemma | 922–937 | — | — | ⬜ | *not described yet* |
| 49 | [`exists_etaClass_supported_diagonal`](49-exists_etaClass_supported_diagonal.md) | lemma | 940–976 | — | — | ⬜ | *not described yet* |
| 50 | [`mapThenComp_eq_comp_map`](50-mapThenComp_eq_comp_map.md) | lemma | 979–984 | — | — | ⬜ | *not described yet* |
| 51 | [`etaAt`](51-etaAt.md) | def | 987–1005 | — | — | ⬜ | *not described yet* |
| 52 | [`toTotalH_etaAt`](52-toTotalH_etaAt.md) | lemma | 1008–1015 | — | — | ⬜ | *not described yet* |
| 53 | [`comp_etaAt`](53-comp_etaAt.md) | lemma | 1018–1041 | — | — | ⬜ | *not described yet* |
| 54 | [`etaAt_naturality`](54-etaAt_naturality.md) | lemma | 1044–1068 | — | — | ⬜ | *not described yet* |
| 55 | [`pullbackAlong_tensorPoint_mulClass`](55-pullbackAlong_tensorPoint_mulClass.md) | lemma | 1071–1087 | — | — | ⬜ | *not described yet* |
| 56 | [`mulClass_eq_comp_etaAt`](56-mulClass_eq_comp_etaAt.md) | lemma | 1090–1105 | — | — | ⬜ | *not described yet* |
| 57 | [`comp_etaAt_basePt`](57-comp_etaAt_basePt.md) | lemma | 1108–1123 | — | — | ⬜ | *not described yet* |
| 58 | [Short definitions: `cupClass`, `lineDegree`, `lineBasis`](58-cupClass-and-2-more.md) | definitions | 1126–1145 | — | — | ⬜ | *not described yet* |
| 59 | [Short theorems: `lineBasis_true`, `lineBasis_false`](59-lineBasis_true-and-1-more.md) | theorems | 1148–1152 | — | — | ⬜ | *not described yet* |
| 60 | [`HasLineFormula`](60-HasLineFormula.md) | def | 1155–1157 | — | — | ⬜ | *not described yet* |
| 61 | [`map_etaAt_onElements`](61-map_etaAt_onElements.md) | lemma | 1160–1175 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/TorsionTheories.lean`](../../TorsionTheories.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/ProperBaseChange/Theorem.lean`](../../ProperBaseChange/Theorem.lean/README.md) · [`src/Lib/PadicComparison/Duality/LineIntegration.lean`](../../../PadicComparison/Duality/LineIntegration.lean/README.md)
<!-- /frag:index -->
