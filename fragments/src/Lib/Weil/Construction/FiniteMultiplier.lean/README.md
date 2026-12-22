<!-- frag:readme file src/Lib/Weil/Construction/FiniteMultiplier.lean -->
# `src/Lib/Weil/Construction/FiniteMultiplier.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1167 · **Fragments:** 56 · **Reviewed:** 0/56 · **Source:** [FiniteMultiplier.lean](../../../../../../src/Lib/Weil/Construction/FiniteMultiplier.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–53 | — | — | ⬜ | *not described yet* |
| 2 | [`New.eq_one_of_apply_apply_eq_neg`](02-New.eq_one_of_apply_apply_eq_neg.md) | lemma | 56–127 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `_root_.New.stdLattice`, `selfDualAddChar`, `traceOneAdele`, `half`](03-_root_.New.stdLattice-and-3-more.md) | definitions | 130–165 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `selfDualAddChar_apply`, `norm_selfDualAddChar`, `continuous_selfDualAddChar`, `selfDualAddChar_star`](04-selfDualAddChar_apply-and-3-more.md) | theorems | 168–187 | — | — | ⬜ | *not described yet* |
| 5 | [`forall_selfDualAddChar_mul_eq_one_iff`](05-forall_selfDualAddChar_mul_eq_one_iff.md) | lemma | 190–208 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `traceOneAdele_mem`, `traceOneAdele_add_star`, `two_mul_half`, `star_half`](06-traceOneAdele_mem-and-3-more.md) | theorems | 211–224 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `selfDualAddChar_eq_one_of_mem`, `selfDualAddChar_congr`](07-selfDualAddChar_eq_one_of_mem-and-1-more.md) | theorems | 227–241 | — | — | ⬜ | *not described yet* |
| 8 | [`semichar`](08-semichar.md) | def | 244–248 | — | — | ⬜ | *not described yet* |
| 9 | [`semichar_eq_ψf`](09-semichar_eq_-f.md) | lemma | 251–270 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `isOfFinOrder_semichar`, `semichar_eq_one_of_dotProduct_self_eq_zero`](10-isOfFinOrder_semichar-and-1-more.md) | theorems | 273–278 | — | — | ⬜ | *not described yet* |
| 11 | [`finVac`](11-finVac.md) | def | 281–284 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `finVac_of_mem`, `finVac_of_notMem`](12-finVac_of_mem-and-1-more.md) | theorems | 287–291 | — | — | ⬜ | *not described yet* |
| 13 | [`finHeisenberg`](13-finHeisenberg.md) | def | 294–310 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `isOpen_stdLattice`, `mem_stdLattice`, `isCompact_stdLattice`](14-isOpen_stdLattice-and-2-more.md) | theorems | 313–343 | — | — | ⬜ | *not described yet* |
| 15 | [`_root_.New.latticeMeasure`](15-_root_.New.latticeMeasure.md) | def | 346–352 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `_root_.New.latticeMeasure_stdLattice`, `star_mulVec_dotProduct_mulVec`, `smul_mem_stdLattice`, `star_dotProduct_mem`](16-_root_.New.latticeMeasure_stdLattice-and-3-more.md) | theorems | 355–376 | — | — | ⬜ | *not described yet* |
| 17 | [`semichar_add`](17-semichar_add.md) | lemma | 379–398 | — | — | ⬜ | *not described yet* |
| 18 | [`finVac_add`](18-finVac_add.md) | lemma | 401–415 | — | — | ⬜ | *not described yet* |
| 19 | [`semichar_mul_self`](19-semichar_mul_self.md) | lemma | 418–421 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_stdLattice_iff_selfDualAddChar`](20-mem_stdLattice_iff_selfDualAddChar.md) | lemma | 424–436 | — | — | ⬜ | *not described yet* |
| 21 | [`_root_.New.integral_selfDualAddChar_stdLattice`](21-_root_.New.integral_selfDualAddChar_stdLattice.md) | lemma | 439–453 | — | — | ⬜ | *not described yet* |
| 22 | [`isVacuum_finVac`](22-isVacuum_finVac.md) | instance | 456–501 | — | — | ⬜ | *not described yet* |
| 23 | [`IsSaturating`](23-IsSaturating.md) | def | 504–534 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `IsSaturating.inv_mul_mem`, `IsSaturating.map_of_le_comap`, `IsSaturating.inv`, `IsSaturating.mul_of_mem`, `IsSaturating.of_mem`, `IsSaturating.val_mem`, `IsSaturating.mul_val_mem`, `mem_subring_matrix_iff`, `ideleAbs_locFullIdele`, `IsSaturating.map_evalAt`](24-IsSaturating.inv_mul_mem-and-9-more.md) | theorems | 537–597 | — | — | ⬜ | *not described yet* |
| 25 | [`IsSaturating.v_det_eq`](25-IsSaturating.v_det_eq.md) | lemma | 600–609 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `IsSaturating.mul_of_mem_intGL`, `exists_eq_mul_diagGL_mul`](26-IsSaturating.mul_of_mem_intGL-and-1-more.md) | theorems | 612–627 | — | — | ⬜ | *not described yet* |
| 27 | [`denominatorIdele`](27-denominatorIdele.md) | def | 630–637 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `coe_inv_denominatorIdele`, `v_denominatorIdele`](28-coe_inv_denominatorIdele-and-1-more.md) | theorems | 640–651 | — | — | ⬜ | *not described yet* |
| 29 | [`isSaturating_diagGL`](29-isSaturating_diagGL.md) | lemma | 654–673 | — | — | ⬜ | *not described yet* |
| 30 | [`IsSaturating.v_det_eq_prod`](30-IsSaturating.v_det_eq_prod.md) | lemma | 676–690 | — | — | ⬜ | *not described yet* |
| 31 | [`IsSaturating.exists_isSaturating`](31-IsSaturating.exists_isSaturating.md) | lemma | 693–702 | — | — | ⬜ | *not described yet* |
| 32 | [`saturatingElem`](32-saturatingElem.md) | def | 705–708 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `IsSaturating.v_det_saturatingElem`, `v_det_saturatingElem_eq_one`](33-IsSaturating.v_det_saturatingElem-and-1-more.md) | theorems | 711–728 | — | — | ⬜ | *not described yet* |
| 34 | [Short definitions: `chiAdelic`, `chiFin`](34-chiAdelic-and-1-more.md) | definitions | 731–753 | — | — | ⬜ | *not described yet* |
| 35 | [`chiFin_congr`](35-chiFin_congr.md) | lemma | 756–760 | — | — | ⬜ | *not described yet* |
| 36 | [`glMultiplier`](36-glMultiplier.md) | def | 763–765 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `IsSaturating.glMultiplier_eq`, `chiFin_det_eq_one_of_mem`, `glMultiplier_mul_of_mem`, `glMultiplier_mul_diagGL_mul`](37-IsSaturating.glMultiplier_eq-and-3-more.md) | theorems | 768–800 | — | — | ⬜ | *not described yet* |
| 38 | [`chiFin_denominatorIdele_inv`](38-chiFin_denominatorIdele_inv.md) | lemma | 803–813 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `chiFin_star`, `chiFin_denominatorIdele_star`](39-chiFin_star-and-1-more.md) | theorems | 816–830 | — | — | ⬜ | *not described yet* |
| 40 | [`glMultiplier_inv`](40-glMultiplier_inv.md) | lemma | 833–846 | — | — | ⬜ | *not described yet* |
| 41 | [Short theorems: `glMultiplier_transposeGL`, `IsSaturating.glMultiplier_transpose`](41-glMultiplier_transposeGL-and-1-more.md) | theorems | 849–863 | — | — | ⬜ | *not described yet* |
| 42 | [`glMultiplier_map_star`](42-glMultiplier_map_star.md) | lemma | 866–881 | — | — | ⬜ | *not described yet* |
| 43 | [`glMultiplier_star`](43-glMultiplier_star.md) | lemma | 884–890 | — | — | ⬜ | *not described yet* |
| 44 | [`glMultiplier_mul_of_map_evalAt_eq_one`](44-glMultiplier_mul_of_map_evalAt_eq_one.md) | lemma | 893–915 | — | — | ⬜ | *not described yet* |
| 45 | [`reindexGL_blockGL_mem_intGL`](45-reindexGL_blockGL_mem_intGL.md) | lemma | 918–926 | — | — | ⬜ | *not described yet* |
| 46 | [`glMultiplier_fromBlocks`](46-glMultiplier_fromBlocks.md) | lemma | 929–953 | — | — | ⬜ | *not described yet* |
| 47 | [`glMultiplier_star_inv_mul`](47-glMultiplier_star_inv_mul.md) | lemma | 956–963 | — | — | ⬜ | *not described yet* |
| 48 | [`glMultiplier_eq_pow_of_local`](48-glMultiplier_eq_pow_of_local.md) | lemma | 966–990 | — | — | ⬜ | *not described yet* |
| 49 | [`IsSaturating.setOf_mulVec_mem_stdLattice`](49-IsSaturating.setOf_mulVec_mem_stdLattice.md) | lemma | 993–1012 | — | — | ⬜ | *not described yet* |
| 50 | [`latticeMeasure_inter_eq_glMultiplier`](50-latticeMeasure_inter_eq_glMultiplier.md) | lemma | 1015–1026 | — | — | ⬜ | *not described yet* |
| 51 | [`norm_glMultiplier_sq`](51-norm_glMultiplier_sq.md) | lemma | 1029–1043 | — | — | ⬜ | *not described yet* |
| 52 | [`finMultiplier`](52-finMultiplier.md) | def | 1046–1050 | — | — | ⬜ | *not described yet* |
| 53 | [`finMultiplier_inv`](53-finMultiplier_inv.md) | lemma | 1053–1059 | — | — | ⬜ | *not described yet* |
| 54 | [`IsSaturating.v_det_mul_v_det`](54-IsSaturating.v_det_mul_v_det.md) | lemma | 1062–1086 | — | — | ⬜ | *not described yet* |
| 55 | [Short theorems: `finMultiplier_eq_one_of_mem`, `finMultiplier_ne_zero`, `norm_finMultiplier_sq`, `Gf.finIdeleAbs_det`, `upsilon_mul_finMultiplier`](55-finMultiplier_eq_one_of_mem-and-4-more.md) | theorems | 1089–1126 | — | — | ⬜ | *not described yet* |
| 56 | [`finMultiplier_eq_of_supportedOn`](56-finMultiplier_eq_of_supportedOn.md) | lemma | 1129–1167 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/LocalFactors.lean`](../../../Adelic/Adeles/LocalFactors.lean/README.md)

**Used by files:** [`src/Lib/ClassField/HeckeCharacter/AlgebraicValues.lean`](../../../ClassField/HeckeCharacter/AlgebraicValues.lean/README.md) · [`src/Lib/SiegelWeil/Mass.lean`](../../../SiegelWeil/Mass.lean/README.md) · [`src/Lib/SiegelWeil/NeighbourLattices.lean`](../../../SiegelWeil/NeighbourLattices.lean/README.md) · [`src/Lib/Weil/Construction/FiniteCocycle.lean`](../FiniteCocycle.lean/README.md) · [`src/Lib/Weil/MixedModel/SchwartzBruhat.lean`](../../MixedModel/SchwartzBruhat.lean/README.md)
<!-- /frag:index -->
