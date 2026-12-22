<!-- frag:readme file src/New/Congruences/FirstOrder/TiedTraces.lean -->
# `src/New/Congruences/FirstOrder/TiedTraces.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 868 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [TiedTraces.lean](../../../../../../src/New/Congruences/FirstOrder/TiedTraces.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`LocalChoice`](02-LocalChoice.md) | structure | 62–91 | — | — | ⬜ | *not described yet* |
| 3 | [`nonempty_localChoice`](03-nonempty_localChoice.md) | lemma | 94–113 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `indLine`, `indDet`, `diamond`](04-indLine-and-2-more.md) | definitions | 116–135 | — | — | ⬜ | *not described yet* |
| 5 | [`transfer_indLine`](05-transfer_indLine.md) | lemma | 138–140 | — | — | ⬜ | *not described yet* |
| 6 | [`indDet_diamond`](06-indDet_diamond.md) | lemma | 143–149 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `placeRep`, `lineRep`](07-placeRep-and-1-more.md) | definitions | 152–175 | — | — | ⬜ | *not described yet* |
| 8 | [`commute_heckeAction_residueRep`](08-commute_heckeAction_residueRep.md) | lemma | 178–190 | — | — | ⬜ | *not described yet* |
| 9 | [`localFormRep_apply_eq_lineRep`](09-localFormRep_apply_eq_lineRep.md) | lemma | 193–206 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_levelSpace_proIwahori`](10-mem_levelSpace_proIwahori.md) | lemma | 209–229 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_parahoricEigenspace_line`](11-mem_parahoricEigenspace_line.md) | lemma | 232–252 | — | — | ⬜ | *not described yet* |
| 12 | [`mem_parahoricEigenspace_det`](12-mem_parahoricEigenspace_det.md) | lemma | 255–278 | — | — | ⬜ | *not described yet* |
| 13 | [`heckeEigenvalues_mem_heckeAlgebra`](13-heckeEigenvalues_mem_heckeAlgebra.md) | lemma | 281–310 | — | — | ⬜ | *not described yet* |
| 14 | [`IsGalRepTwist`](14-IsGalRepTwist.md) | def | 313–317 | — | — | ⬜ | *not described yet* |
| 15 | [`IsGalRepTwist.coe_apply`](15-IsGalRepTwist.coe_apply.md) | lemma | 320–323 | — | — | ⬜ | *not described yet* |
| 16 | [`charpoly_coeff_mem_heckeAlgebra`](16-charpoly_coeff_mem_heckeAlgebra.md) | lemma | 326–354 | — | — | ⬜ | *not described yet* |
| 17 | [`IsCongruent`](17-IsCongruent.md) | def | 357–361 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_indicator_isCongruent`](18-exists_indicator_isCongruent.md) | lemma | 364–413 | — | — | ⬜ | *not described yet* |
| 19 | [`traceElement`](19-traceElement.md) | def | 416–428 | — | — | ⬜ | *not described yet* |
| 20 | [`tameTrace`](20-tameTrace.md) | def | 431–436 | — | — | ⬜ | *not described yet* |
| 21 | [`tameTrace_one`](21-tameTrace_one.md) | lemma | 439–446 | — | — | ⬜ | *not described yet* |
| 22 | [`tiedIdeal`](22-tiedIdeal.md) | def | 449–458 | — | — | ⬜ | *not described yet* |
| 23 | [`weightedSum_mul_heckeAction_eq_of_eigen`](23-weightedSum_mul_heckeAction_eq_of_eigen.md) | lemma | 461–520 | — | — | ⬜ | *not described yet* |
| 24 | [`tameTrace_smul_eq_diamond_sub_one`](24-tameTrace_smul_eq_diamond_sub_one.md) | lemma | 523–566 | — | — | ⬜ | *not described yet* |
| 25 | [`aevalHecke`](25-aevalHecke.md) | abbrev | 569–579 | — | — | ⬜ | *not described yet* |
| 26 | [`tameTrace_smul_eq_aevalHecke`](26-tameTrace_smul_eq_aevalHecke.md) | lemma | 582–629 | — | — | ⬜ | *not described yet* |
| 27 | [`weightedSum_indDet_mul_tameTrace`](27-weightedSum_indDet_mul_tameTrace.md) | lemma | 632–661 | — | — | ⬜ | *not described yet* |
| 28 | [`norm_mul_traceElement_tameGenerator_eq_zero`](28-norm_mul_traceElement_tameGenerator_eq_zero.md) | lemma | 664–676 | — | — | ⬜ | *not described yet* |
| 29 | [`weightedSum_indLine_mem_levelSpace`](29-weightedSum_indLine_mem_levelSpace.md) | lemma | 679–689 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_aevalHecke_weightedSum`](30-exists_aevalHecke_weightedSum.md) | lemma | 692–716 | — | — | ⬜ | *not described yet* |
| 31 | [`map_aevalHecke_valMinAbs_mul_tameTrace`](31-map_aevalHecke_valMinAbs_mul_tameTrace.md) | lemma | 719–766 | — | — | ⬜ | *not described yet* |
| 32 | [`lineRep_mul_eq_self`](32-lineRep_mul_eq_self.md) | lemma | 769–796 | — | — | ⬜ | *not described yet* |
| 33 | [`heckeAction_mul_norm_mul_eq_zero`](33-heckeAction_mul_norm_mul_eq_zero.md) | lemma | 799–868 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/LocalGlobal/IwahoriCompatibility.lean`](../../../../Lib/GaloisRep/LocalGlobal/IwahoriCompatibility.lean/README.md) · [`src/Lib/GaloisRep/TaylorWiles.lean`](../../../../Lib/GaloisRep/TaylorWiles.lean/README.md) · [`src/Lib/LocalGL/SphericalChainLemma.lean`](../../../../Lib/LocalGL/SphericalChainLemma.lean/README.md) · [`src/New/Congruences/FirstOrder/OnePrime.lean`](../OnePrime.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/AuxiliaryPrimeTie.lean`](../AuxiliaryPrimeTie.lean/README.md)
<!-- /frag:index -->
