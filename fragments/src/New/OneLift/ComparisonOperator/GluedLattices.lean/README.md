<!-- frag:readme file src/New/OneLift/ComparisonOperator/GluedLattices.lean -->
# `src/New/OneLift/ComparisonOperator/GluedLattices.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 912 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [GluedLattices.lean](../../../../../../src/New/OneLift/ComparisonOperator/GluedLattices.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`_root_.New.LevelPlaces.chosenModulusSq`](02-_root_.New.LevelPlaces.chosenModulusSq.md) | abbrev | 73–75 | — | — | ⬜ | *not described yet* |
| 3 | [`map_block_eq_blockGL`](03-map_block_eq_blockGL.md) | lemma | 78–88 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `levelModulus_ideal_le`, `places_levelModulus_false`](04-levelModulus_ideal_le-and-1-more.md) | theorems | 91–102 | — | — | ⬜ | *not described yet* |
| 5 | [`reduceToChosenModulusSq`](05-reduceToChosenModulusSq.md) | abbrev | 105–107 | — | — | ⬜ | *not described yet* |
| 6 | [`liftMod_mem_supportedOn`](06-liftMod_mem_supportedOn.md) | lemma | 110–116 | — | — | ⬜ | *not described yet* |
| 7 | [`atPlace_twistPlace_eq_one`](07-atPlace_twistPlace_eq_one.md) | lemma | 119–133 | — | — | ⬜ | *not described yet* |
| 8 | [`DividedSplitting`](08-DividedSplitting.md) | structure | 136–152 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `_root_.New.DescentPair.genIdele`, `_root_.New.DescentPair.genIntAdele`](09-_root_.New.DescentPair.genIdele-and-1-more.md) | definitions | 155–162 | — | — | ⬜ | *not described yet* |
| 10 | [`genIdele_apply_of_notMem`](10-genIdele_apply_of_notMem.md) | lemma | 165–170 | — | — | ⬜ | *not described yet* |
| 11 | [`reduction_levelModulus_eq_zero_iff`](11-reduction_levelModulus_eq_zero_iff.md) | lemma | 173–190 | — | — | ⬜ | *not described yet* |
| 12 | [`genResidue`](12-genResidue.md) | abbrev | 193–198 | — | — | ⬜ | *not described yet* |
| 13 | [`genResidue_smul_eq_inclMatrix_iff`](13-genResidue_smul_eq_inclMatrix_iff.md) | lemma | 201–243 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `kernelVector`, `rowFixingLevel`](14-kernelVector-and-1-more.md) | definitions | 246–285 | — | — | ⬜ | *not described yet* |
| 15 | [`kernelClassSum`](15-kernelClassSum.md) | def | 288–302 | — | — | ⬜ | *not described yet* |
| 16 | [`DividedLattice`](16-DividedLattice.md) | structure | 305–325 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `DividedLattice.reducedInverse`, `DividedLattice.weilScalar`](17-DividedLattice.reducedInverse-and-1-more.md) | definitions | 328–340 | — | — | ⬜ | *not described yet* |
| 18 | [`DividedLattice.reduceAt_conj_eq_one`](18-DividedLattice.reduceAt_conj_eq_one.md) | lemma | 343–401 | — | — | ⬜ | *not described yet* |
| 19 | [`DividedLattice.exists_reducedInverse_eq`](19-DividedLattice.exists_reducedInverse_eq.md) | lemma | 404–446 | — | — | ⬜ | *not described yet* |
| 20 | [`DividedSplitting.stackOverGenScalar`](20-DividedSplitting.stackOverGenScalar.md) | def | 449–455 | — | — | ⬜ | *not described yet* |
| 21 | [`rowFixingLevel_le_levelOf`](21-rowFixingLevel_le_levelOf.md) | lemma | 458–482 | — | — | ⬜ | *not described yet* |
| 22 | [`congruenceGroup`](22-congruenceGroup.md) | def | 485–492 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_congruenceGroup_iff`](23-mem_congruenceGroup_iff.md) | lemma | 495–502 | — | — | ⬜ | *not described yet* |
| 24 | [`reduceAt_liftMod_congruenceGroup`](24-reduceAt_liftMod_congruenceGroup.md) | lemma | 505–520 | — | — | ⬜ | *not described yet* |
| 25 | [`IsBlockNormalised`](25-IsBlockNormalised.md) | def | 523–532 | — | — | ⬜ | *not described yet* |
| 26 | [`IsGlued`](26-IsGlued.md) | structure | 535–558 | — | — | ⬜ | *not described yet* |
| 27 | [`IsGlued.indicator_eq_sum`](27-IsGlued.indicator_eq_sum.md) | lemma | 561–580 | — | — | ⬜ | *not described yet* |
| 28 | [`productForm`](28-productForm.md) | def | 583–593 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_congruenceGroup_inv_eq_one_sub`](29-exists_congruenceGroup_inv_eq_one_sub.md) | lemma | 596–619 | — | — | ⬜ | *not described yet* |
| 30 | [`glueMatrix`](30-glueMatrix.md) | def | 622–629 | — | — | ⬜ | *not described yet* |
| 31 | [`isBlockNormalised_iff`](31-isBlockNormalised_iff.md) | lemma | 632–680 | — | — | ⬜ | *not described yet* |
| 32 | [`reducedInverse_mul_eq_iff`](32-reducedInverse_mul_eq_iff.md) | lemma | 683–710 | — | — | ⬜ | *not described yet* |
| 33 | [`mul_congruenceGroup_eq_smul_iff`](33-mul_congruenceGroup_eq_smul_iff.md) | lemma | 713–723 | — | — | ⬜ | *not described yet* |
| 34 | [`isBlockNormalised_mul_iff`](34-isBlockNormalised_mul_iff.md) | lemma | 726–751 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_divisor_assoc_stackOverGenScalar`](35-exists_divisor_assoc_stackOverGenScalar.md) | lemma | 754–783 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_genResidue_mul_stackOverGenScalar_eq_zero`](36-exists_genResidue_mul_stackOverGenScalar_eq_zero.md) | lemma | 786–801 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_mul_glueMatrix_eq`](37-exists_mul_glueMatrix_eq.md) | lemma | 804–834 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_isGlued`](38-exists_isGlued.md) | lemma | 837–912 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/OneLift/ComparisonOperator/OneExchange.lean`](../OneExchange.lean/README.md) · [`src/New/OneLift/TestedForms.lean`](../../TestedForms.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/GridFirstColumns.lean`](../../../Determinant/AuxiliaryForms/GridFirstColumns.lean/README.md) · [`src/New/OneLift/ComparisonOperator/GluedForms.lean`](../GluedForms.lean/README.md) · [`src/New/OneLift/ComparisonOperator/LineCoordinates.lean`](../LineCoordinates.lean/README.md) · [`src/New/OneLift/FalseLifts/HyperbolicPlaneStep.lean`](../../FalseLifts/HyperbolicPlaneStep.lean/README.md) · [`src/New/OneLift/HeckeValues/CentralAction.lean`](../../HeckeValues/CentralAction.lean/README.md)
<!-- /frag:index -->
