<!-- frag:readme file src/Lib/Shimura/CongruenceRelation/HeckeNeighbours.lean -->
# `src/Lib/Shimura/CongruenceRelation/HeckeNeighbours.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1109 · **Fragments:** 35 · **Reviewed:** 0/35 · **Source:** [HeckeNeighbours.lean](../../../../../../src/Lib/Shimura/CongruenceRelation/HeckeNeighbours.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_residue_torsion_emb`](02-exists_residue_torsion_emb.md) | lemma | 60–109 | — | — | ⬜ | *not described yet* |
| 3 | [`smul_torsionClass_eq_zero_iff`](03-smul_torsionClass_eq_zero_iff.md) | lemma | 112–125 | — | — | ⬜ | *not described yet* |
| 4 | [`invHeckeIsogeny_inv_at_eq_basicCosetRep`](04-invHeckeIsogeny_inv_at_eq_basicCosetRep.md) | lemma | 128–139 | — | — | ⬜ | *not described yet* |
| 5 | [`invHeckeIsogeny_inv_mulVec_of_ne`](05-invHeckeIsogeny_inv_mulVec_of_ne.md) | lemma | 142–154 | — | — | ⬜ | *not described yet* |
| 6 | [`isScalarFrame_invHeckeIsogeny`](06-isScalarFrame_invHeckeIsogeny.md) | lemma | 157–180 | — | — | ⬜ | *not described yet* |
| 7 | [`torsionClass_inv_mulVec_eq_of_mem_levelTorsion`](07-torsionClass_inv_mulVec_eq_of_mem_levelTorsion.md) | lemma | 183–207 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_torsionBySet_of_pow_smul_eq_zero_of_torsionClass_inv_mulVec_eq_zero`](08-mem_torsionBySet_of_pow_smul_eq_zero_of_torsionClass_inv_mul.md) | lemma | 210–259 | — | — | ⬜ | *not described yet* |
| 9 | [`mul_card_preimage_singleton`](09-mul_card_preimage_singleton.md) | lemma | 262–290 | — | — | ⬜ | *not described yet* |
| 10 | [`q_pow_smul_torsionClass_eq_zero`](10-q_pow_smul_torsionClass_eq_zero.md) | lemma | 293–314 | — | — | ⬜ | *not described yet* |
| 11 | [`pow_smul_conj_pow_smul_eq_zero`](11-pow_smul_conj_pow_smul_eq_zero.md) | lemma | 317–333 | — | — | ⬜ | *not described yet* |
| 12 | [`iterateFrobenius_comp_eq_of_ker_eq`](12-iterateFrobenius_comp_eq_of_ker_eq.md) | lemma | 336–345 | — | — | ⬜ | *not described yet* |
| 13 | [`comp_nsmul_id_eq_zero_of_torsionPoint`](13-comp_nsmul_id_eq_zero_of_torsionPoint.md) | lemma | 348–362 | — | — | ⬜ | *not described yet* |
| 14 | [`torsionPoint_comp_eq_of_mem_levelTorsion`](14-torsionPoint_comp_eq_of_mem_levelTorsion.md) | lemma | 365–380 | — | — | ⬜ | *not described yet* |
| 15 | [`nsmul_eq_zero_of_torsionPoint_comp_eq_zero`](15-nsmul_eq_zero_of_torsionPoint_comp_eq_zero.md) | lemma | 383–393 | — | — | ⬜ | *not described yet* |
| 16 | [`mem_torsionBySet_of_pow_smul_eq_zero_of_torsionPoint_comp_eq_zero`](16-mem_torsionBySet_of_pow_smul_eq_zero_of_torsionPoint_comp_eq.md) | lemma | 396–411 | — | — | ⬜ | *not described yet* |
| 17 | [`torsionPoint_comp_of_heckeIsogeny`](17-torsionPoint_comp_of_heckeIsogeny.md) | lemma | 414–434 | — | — | ⬜ | *not described yet* |
| 18 | [`torsionPoint_comp_eq_zero_iff_mem`](18-torsionPoint_comp_eq_zero_iff_mem.md) | lemma | 437–466 | — | — | ⬜ | *not described yet* |
| 19 | [`pairing_smul_eq_of_comp_eq_smul`](19-pairing_smul_eq_of_comp_eq_smul.md) | lemma | 469–489 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_factor_of_conj_pow_smul_factors`](20-exists_factor_of_conj_pow_smul_factors.md) | lemma | 492–531 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_of_comp_eq_of_pull_picClass_eq`](21-eq_of_comp_eq_of_pull_picClass_eq.md) | lemma | 534–559 | — | — | ⬜ | *not described yet* |
| 22 | [`frobeniusTwist`](22-frobeniusTwist.md) | def | 562–575 | — | — | ⬜ | *not described yet* |
| 23 | [`IsTwistedReduction`](23-IsTwistedReduction.md) | structure | 578–596 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_isTwistedReduction`](24-exists_isTwistedReduction.md) | lemma | 599–611 | — | — | ⬜ | *not described yet* |
| 25 | [`IsTwistedReduction.pull_picClass_eq_nsmul`](25-IsTwistedReduction.pull_picClass_eq_nsmul.md) | lemma | 614–627 | — | — | ⬜ | *not described yet* |
| 26 | [`IsTwistedReduction.surjective`](26-IsTwistedReduction.surjective.md) | lemma | 630–653 | — | — | ⬜ | *not described yet* |
| 27 | [`IsTwistedReduction.comp_nsmul_id_eq_zero`](27-IsTwistedReduction.comp_nsmul_id_eq_zero.md) | lemma | 656–685 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_isTwistedReduction_isIsogeny`](28-exists_isTwistedReduction_isIsogeny.md) | lemma | 688–716 | — | — | ⬜ | *not described yet* |
| 29 | [`IsTwistedReduction.exists_comp_eq_smul`](29-IsTwistedReduction.exists_comp_eq_smul.md) | lemma | 719–790 | — | — | ⬜ | *not described yet* |
| 30 | [`IsTwistedReduction.eq_of_conj_pow_smul_factors`](30-IsTwistedReduction.eq_of_conj_pow_smul_factors.md) | lemma | 793–830 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_apply_eq_conj_pow_smul_of_comp_eq_zero`](31-exists_apply_eq_conj_pow_smul_of_comp_eq_zero.md) | lemma | 833–855 | — | — | ⬜ | *not described yet* |
| 32 | [`_root_.New.PEL.IsGoodAt.exists_coprime`](32-_root_.New.PEL.IsGoodAt.exists_coprime.md) | lemma | 858–863 | — | — | ⬜ | *not described yet* |
| 33 | [`pow_mul_sectionCount_eq_of_sup_span_eq`](33-pow_mul_sectionCount_eq_of_sup_span_eq.md) | lemma | 866–898 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_comp_eq_and_eq_of_sectionCount_eq`](34-exists_comp_eq_and_eq_of_sectionCount_eq.md) | lemma | 901–995 | — | — | ⬜ | *not described yet* |
| 35 | [`New.Variety.UniversalFamily.exists_ne_bot_factorsThrough_sup`](35-New.Variety.UniversalFamily.exists_ne_bot_factorsThrough_sup.md) | lemma | 998–1109 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/CongruenceRelation/KernelReduction.lean`](../KernelReduction.lean/README.md) · [`src/Lib/Shimura/IntegralModel/UniversalFamily.lean`](../../IntegralModel/UniversalFamily.lean/README.md)

**Used by files:** [`src/Lib/Shimura/IntegralModel/TowerExistence.lean`](../../IntegralModel/TowerExistence.lean/README.md)
<!-- /frag:index -->
