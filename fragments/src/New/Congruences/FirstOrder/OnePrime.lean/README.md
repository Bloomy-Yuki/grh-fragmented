<!-- frag:readme file src/New/Congruences/FirstOrder/OnePrime.lean -->
# `src/New/Congruences/FirstOrder/OnePrime.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 940 · **Fragments:** 46 · **Reviewed:** 0/46 · **Source:** [OnePrime.lean](../../../../../../src/New/Congruences/FirstOrder/OnePrime.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`IsReductionMod`](02-IsReductionMod.md) | def | 57–61 | — | — | ⬜ | *not described yet* |
| 3 | [`IsReductionMod.natCast_eq_zero`](03-IsReductionMod.natCast_eq_zero.md) | lemma | 64–66 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_isReductionMod`](04-exists_isReductionMod.md) | lemma | 69–90 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `mul_sum_monoidHom`, `sum_monoidHom_mul`, `nsmul_eq_norm_mul`, `nsmul_eq_mul_norm`](05-mul_sum_monoidHom-and-3-more.md) | theorems | 93–126 | — | — | ⬜ | *not described yet* |
| 6 | [`map_nsmul_eq_mul_norm`](06-map_nsmul_eq_mul_norm.md) | lemma | 129–152 | — | — | ⬜ | *not described yet* |
| 7 | [`commutingProd`](07-commutingProd.md) | def | 155–159 | — | — | ⬜ | *not described yet* |
| 8 | [`commutingProd_update`](08-commutingProd_update.md) | lemma | 162–170 | — | — | ⬜ | *not described yet* |
| 9 | [`commutingProd_sum`](09-commutingProd_sum.md) | lemma | 173–192 | — | — | ⬜ | *not described yet* |
| 10 | [`familyCoeff`](10-familyCoeff.md) | def | 195–201 | — | — | ⬜ | *not described yet* |
| 11 | [`commute_familyCoeff`](11-commute_familyCoeff.md) | lemma | 204–210 | — | — | ⬜ | *not described yet* |
| 12 | [`familyCoeff_empty`](12-familyCoeff_empty.md) | lemma | 213–231 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_familyCoeff_eq_mul`](13-exists_familyCoeff_eq_mul.md) | lemma | 234–247 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_empty_eq_sum_and_insert_eq_mul`](14-exists_empty_eq_sum_and_insert_eq_mul.md) | lemma | 250–269 | — | — | ⬜ | *not described yet* |
| 15 | [`coeff_mul_C_sub_X_mul_C_of_notMem`](15-coeff_mul_C_sub_X_mul_C_of_notMem.md) | lemma | 272–279 | — | — | ⬜ | *not described yet* |
| 16 | [`coeff_mul_C_sub_X_mul_C_insert`](16-coeff_mul_C_sub_X_mul_C_insert.md) | lemma | 282–289 | — | — | ⬜ | *not described yet* |
| 17 | [`map_top_coeff_mul_C_sub_X_mul_C_eq_zero`](17-map_top_coeff_mul_C_sub_X_mul_C_eq_zero.md) | lemma | 292–327 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_map_pow_mul_family_eq_mul_norm`](18-exists_map_pow_mul_family_eq_mul_norm.md) | lemma | 330–400 | — | — | ⬜ | *not described yet* |
| 19 | [`residueLineStabilizer`](19-residueLineStabilizer.md) | def | 403–421 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `mem_residueLineStabilizer`, `mul_apply_zero_of_mem_residueLineStabilizer`](20-mem_residueLineStabilizer-and-1-more.md) | theorems | 424–442 | — | — | ⬜ | *not described yet* |
| 21 | [`firstEntry`](21-firstEntry.md) | def | 445–451 | — | — | ⬜ | *not described yet* |
| 22 | [`coe_firstEntry`](22-coe_firstEntry.md) | lemma | 454–455 | — | — | ⬜ | *not described yet* |
| 23 | [`firstEntry_conj_diagGL`](23-firstEntry_conj_diagGL.md) | lemma | 458–468 | — | — | ⬜ | *not described yet* |
| 24 | [`transfer_firstEntry_diagGL`](24-transfer_firstEntry_diagGL.md) | lemma | 471–511 | — | — | ⬜ | *not described yet* |
| 25 | [`map_toGL_transvection_eq_one`](25-map_toGL_transvection_eq_one.md) | lemma | 514–527 | — | — | ⬜ | *not described yet* |
| 26 | [`transfer_firstEntry_diagGL_mulSingle`](26-transfer_firstEntry_diagGL_mulSingle.md) | lemma | 530–543 | — | — | ⬜ | *not described yet* |
| 27 | [`transfer_firstEntry`](27-transfer_firstEntry.md) | lemma | 546–569 | — | — | ⬜ | *not described yet* |
| 28 | [`transfer_comp_firstEntry`](28-transfer_comp_firstEntry.md) | lemma | 572–583 | — | — | ⬜ | *not described yet* |
| 29 | [`residueUnit`](29-residueUnit.md) | def | 586–594 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `eq_residueUnit`, `reduceGL_mem_iff_mem_residuePreimage`, `reduceGL_mem_residueLineStabilizer_iff`, `firstEntry_reduceGL`, `det_reduceGL`](30-eq_residueUnit-and-4-more.md) | theorems | 597–637 | — | — | ⬜ | *not described yet* |
| 31 | [`det_firstEntry_reduceGL_eq_one_of_mem_proIwahori`](31-det_firstEntry_reduceGL_eq_one_of_mem_proIwahori.md) | lemma | 640–651 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_residue_log`](32-exists_residue_log.md) | lemma | 654–671 | — | — | ⬜ | *not described yet* |
| 33 | [`map_eq_of_weights_modEq`](33-map_eq_of_weights_modEq.md) | lemma | 674–693 | — | — | ⬜ | *not described yet* |
| 34 | [`weightedSum`](34-weightedSum.md) | def | 696–702 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `weightedSum_apply`, `weightedSum_one`](35-weightedSum_apply-and-1-more.md) | theorems | 705–710 | — | — | ⬜ | *not described yet* |
| 36 | [`mul_weightedSum`](36-mul_weightedSum.md) | lemma | 713–721 | — | — | ⬜ | *not described yet* |
| 37 | [`weightedSum_mul`](37-weightedSum_mul.md) | lemma | 724–732 | — | — | ⬜ | *not described yet* |
| 38 | [Short definitions: `cosetNorm`, `cosetNormInv`, `cosetDerivative`, `cosetComponent`](38-cosetNorm-and-3-more.md) | definitions | 735–757 | — | — | ⬜ | *not described yet* |
| 39 | [`cosetNorm_mul_sum_mul`](39-cosetNorm_mul_sum_mul.md) | lemma | 760–776 | — | — | ⬜ | *not described yet* |
| 40 | [`cosetNorm_mul_norm`](40-cosetNorm_mul_norm.md) | lemma | 779–780 | — | — | ⬜ | *not described yet* |
| 41 | [`transfer_eq_prod_cosetComponent`](41-transfer_eq_prod_cosetComponent.md) | lemma | 783–797 | — | — | ⬜ | *not described yet* |
| 42 | [`map_cosetNorm_mul_weightedSum_mul_cosetNormInv`](42-map_cosetNorm_mul_weightedSum_mul_cosetNormInv.md) | lemma | 800–824 | — | — | ⬜ | *not described yet* |
| 43 | [`map_sub_one_mul_weightedSum_valMinAbs`](43-map_sub_one_mul_weightedSum_valMinAbs.md) | lemma | 827–837 | — | — | ⬜ | *not described yet* |
| 44 | [`exists_map_valMinAbs_mul_sub_one`](44-exists_map_valMinAbs_mul_sub_one.md) | lemma | 840–881 | — | — | ⬜ | *not described yet* |
| 45 | [`map_valMinAbs_eq_zero_of_shift`](45-map_valMinAbs_eq_zero_of_shift.md) | lemma | 884–899 | — | — | ⬜ | *not described yet* |
| 46 | [`exists_map_nsmul_mul_sub_one_eq_sum_mul`](46-exists_map_nsmul_mul_sub_one_eq_sum_mul.md) | lemma | 902–940 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Unramified/HeckeGL.lean`](../../../../Lib/Weil/Unramified/HeckeGL.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/TiedTraces.lean`](../TiedTraces.lean/README.md)
<!-- /frag:index -->
