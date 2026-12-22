<!-- frag:readme file src/Lib/Adelic/Adeles/IdeleModulus.lean -->
# `src/Lib/Adelic/Adeles/IdeleModulus.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 659 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [IdeleModulus.lean](../../../../../../src/Lib/Adelic/Adeles/IdeleModulus.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`ideleAbs`](02-ideleAbs.md) | def | 66–78 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `ideleAbs_apply`, `ideleAbs_nonneg_and_ne_zero`, `ideleAbs_pos`, `ideleAbs_eq_prod_of_v_eq_one`, `ideleAbs_finIdeleIncl_eq_one`](03-ideleAbs_apply-and-4-more.md) | theorems | 81–107 | — | — | ⬜ | *not described yet* |
| 4 | [`continuous_ideleAbs`](04-continuous_ideleAbs.md) | lemma | 110–120 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `finprod_norm_algebraMap_apply`, `ideleAbs_toAdele`](05-finprod_norm_algebraMap_apply-and-1-more.md) | theorems | 123–139 | — | — | ⬜ | *not described yet* |
| 6 | [`ideleAbs_star`](06-ideleAbs_star.md) | lemma | 142–154 | — | — | ⬜ | *not described yet* |
| 7 | [`ideleAbs_eq_one_of_mem_unitary`](07-ideleAbs_eq_one_of_mem_unitary.md) | lemma | 157–165 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `v_uniformizer_inv_mul_le_one_iff`, `norm_locField_eq_q_zpow`](08-v_uniformizer_inv_mul_le_one_iff-and-1-more.md) | theorems | 168–199 | — | — | ⬜ | *not described yet* |
| 9 | [`eq_norm_inv_of_uniformizer`](09-eq_norm_inv_of_uniformizer.md) | lemma | 202–212 | — | — | ⬜ | *not described yet* |
| 10 | [`isValuationPair_Ô`](10-isValuationPair_O.md) | lemma | 215–231 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `instance [IsCMField E] : IsStarStable (Ô E)`, `finIdeleAbs`](11-instance-IsCMField-E-IsStarStable-O-E-and-1-more.md) | definitions | 234–241 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `finIdeleAbs_apply`, `finIdeleAbs_principalIdele`, `finIdeleAbs_locIdele`, `reduceAt_surjective`](12-finIdeleAbs_apply-and-3-more.md) | theorems | 244–268 | — | — | ⬜ | *not described yet* |
| 13 | [`genIndex_locIdele_of_v_eq_exp_neg_one`](13-genIndex_locIdele_of_v_eq_exp_neg_one.md) | lemma | 271–287 | — | — | ⬜ | *not described yet* |
| 14 | [`genIndex_eq_inv_finIdeleAbs`](14-genIndex_eq_inv_finIdeleAbs.md) | lemma | 290–312 | — | — | ⬜ | *not described yet* |
| 15 | [`genIndex_eq_inv_norm`](15-genIndex_eq_inv_norm.md) | lemma | 315–330 | — | — | ⬜ | *not described yet* |
| 16 | [`map_mulVec_haar_finAdele`](16-map_mulVec_haar_finAdele.md) | lemma | 333–348 | — | — | ⬜ | *not described yet* |
| 17 | [`volume_map_mulVec_adele`](17-volume_map_mulVec_adele.md) | lemma | 351–390 | — | — | ⬜ | *not described yet* |
| 18 | [`det_star`](18-det_star.md) | lemma | 393–397 | — | — | ⬜ | *not described yet* |
| 19 | [`volume_map_mul_mul_adele`](19-volume_map_mul_mul_adele.md) | lemma | 400–422 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `New.genIndex_algebraMap`, `New.genIndex_natCast`](20-New.genIndex_algebraMap-and-1-more.md) | theorems | 425–454 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `instance : Free (𝔸f K) (𝔸f L)`, `instance : Module.Finite (𝔸f K) (𝔸f L)`, `adeleNorm`](21-instance-Free-Af-K-Af-L-and-2-more.md) | definitions | 457–481 | — | — | ⬜ | *not described yet* |
| 22 | [`continuous_adeleNorm`](22-continuous_adeleNorm.md) | lemma | 484–492 | — | — | ⬜ | *not described yet* |
| 23 | [`adeleNorm_algebraMap`](23-adeleNorm_algebraMap.md) | lemma | 495–510 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `adeleNorm_finAdeleIncl`, `finAdeleIncl_adeleNorm`](24-adeleNorm_finAdeleIncl-and-1-more.md) | theorems | 513–527 | — | — | ⬜ | *not described yet* |
| 25 | [`localNorm`](25-localNorm.md) | def | 530–534 | — | — | ⬜ | *not described yet* |
| 26 | [`adeleNorm_mem_Ô`](26-adeleNorm_mem_O.md) | lemma | 537–543 | — | — | ⬜ | *not described yet* |
| 27 | [`adeleNorm_locIdele`](27-adeleNorm_locIdele.md) | lemma | 546–562 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `v_adeleNorm_eq_one`, `adeleNorm_star`, `units_map_adeleNorm_star`](28-v_adeleNorm_eq_one-and-2-more.md) | theorems | 565–592 | — | — | ⬜ | *not described yet* |
| 29 | [`finIdeleAbs_adeleNorm`](29-finIdeleAbs_adeleNorm.md) | lemma | 595–635 | — | — | ⬜ | *not described yet* |
| 30 | [`norm_localNorm`](30-norm_localNorm.md) | lemma | 638–644 | — | — | ⬜ | *not described yet* |
| 31 | [`v_localNorm`](31-v_localNorm.md) | lemma | 647–659 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/Ideles.lean`](../../../ClassField/Places/Ideles.lean/README.md) · [`src/Lib/Weil/DualPair/Kronecker.lean`](../../../Weil/DualPair/Kronecker.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Witt/WittTheorem.lean`](../../Witt/WittTheorem.lean/README.md) · [`src/Lib/ClassField/HeckeL/IdelicThetaSum.lean`](../../../ClassField/HeckeL/IdelicThetaSum.lean/README.md) · [`src/Lib/ClassField/Local/ArtinMap.lean`](../../../ClassField/Local/ArtinMap.lean/README.md) · [`src/Lib/General/NumberTheory/CMFields.lean`](../../../General/NumberTheory/CMFields.lean/README.md)
<!-- /frag:index -->
