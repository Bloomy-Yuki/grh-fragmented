<!-- frag:readme file src/Lib/ClassField/Places/DecompositionCompletion.lean -->
# `src/Lib/ClassField/Places/DecompositionCompletion.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 903 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [DecompositionCompletion.lean](../../../../../../src/Lib/ClassField/Places/DecompositionCompletion.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `valuation_comap_intQpBar_lt_one`, `toSubring_valRingBelow_intQpBar`](02-valuation_comap_intQpBar_lt_one-and-1-more.md) | theorems | 67–78 | — | — | ⬜ | *not described yet* |
| 3 | [`valRingBelowEquivPadicInt`](03-valRingBelowEquivPadicInt.md) | def | 81–83 | — | — | ⬜ | *not described yet* |
| 4 | [`Selmer.residueCard_padic`](04-Selmer.residueCard_padic.md) | lemma | 86–91 | — | — | ⬜ | *not described yet* |
| 5 | [`isLocalGalois_padic`](05-isLocalGalois_padic.md) | instance | 94–103 | — | — | ⬜ | *not described yet* |
| 6 | [`padic_mem_topologicalClosure`](06-padic_mem_topologicalClosure.md) | lemma | 106–110 | — | — | ⬜ | *not described yet* |
| 7 | [`denseRange_emb_padicAlgCl`](07-denseRange_emb_padicAlgCl.md) | lemma | 113–137 | — | — | ⬜ | *not described yet* |
| 8 | [`Selmer.IsCompletionGroup`](08-Selmer.IsCompletionGroup.md) | def | 140–146 | — | — | ⬜ | *not described yet* |
| 9 | [`Period.isLocalGalois_of_isOpenEmbedding`](09-Period.isLocalGalois_of_isOpenEmbedding.md) | lemma | 149–170 | — | — | ⬜ | *not described yet* |
| 10 | [`GaloisRep.InducesPlace`](10-GaloisRep.InducesPlace.md) | def | 173–187 | — | — | ⬜ | *not described yet* |
| 11 | [`smul_eq_self_of_mem_decompGroup_of_mem_closure`](11-smul_eq_self_of_mem_decompGroup_of_mem_closure.md) | lemma | 190–210 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_inducesPlace`](12-exists_inducesPlace.md) | lemma | 213–295 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `EmbeddedNumberField`, `instance {K : Type*} [Field K] [NumberField K] [Algebra K Ω…`](13-EmbeddedNumberField-and-1-more.md) | definitions | 298–315 | — | — | ⬜ | *not described yet* |
| 14 | [`IsPadicAt`](14-IsPadicAt.md) | structure | 318–337 | — | — | ⬜ | *not described yet* |
| 15 | [`IsCompletionEmb`](15-IsCompletionEmb.md) | class | 340–346 | — | — | ⬜ | *not described yet* |
| 16 | [`isPlaceOver_placeOfEmb`](16-isPlaceOver_placeOfEmb.md) | lemma | 349–355 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_comap_intQpBar_eq`](17-exists_comap_intQpBar_eq.md) | lemma | 358–372 | — | — | ⬜ | *not described yet* |
| 18 | [`nonempty_isCompletionEmb_of_isPadicAt`](18-nonempty_isCompletionEmb_of_isPadicAt.md) | lemma | 375–432 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `IsPadicAt.residueCard_eq`, `IsPadicAt.isUniformiser_iff`](19-IsPadicAt.residueCard_eq-and-1-more.md) | theorems | 435–450 | — | — | ⬜ | *not described yet* |
| 20 | [`IsPlaceOver.exists_isCompletionEmb`](20-IsPlaceOver.exists_isCompletionEmb.md) | lemma | 453–485 | — | — | ⬜ | *not described yet* |
| 21 | [`cocycleKer`](21-cocycleKer.md) | def | 488–512 | — | — | ⬜ | *not described yet* |
| 22 | [`sah`](22-sah.md) | lemma | 515–528 | — | — | ⬜ | *not described yet* |
| 23 | [`cocycle_conj_eq_smul`](23-cocycle_conj_eq_smul.md) | lemma | 531–542 | — | — | ⬜ | *not described yet* |
| 24 | [`isLocalGalois_and_residueCard_eq_and_isUniformiser`](24-isLocalGalois_and_residueCard_eq_and_isUniformiser.md) | lemma | 545–620 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `isLocalGalois_decompGroup`, `residueCard_fixedFieldOf_decompGroup`, `isUniformiser_map_fixedFieldOf_decompGroup`](25-isLocalGalois_decompGroup-and-2-more.md) | theorems | 623–645 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_uniformiser`](26-exists_uniformiser.md) | lemma | 648–657 | — | — | ⬜ | *not described yet* |
| 27 | [`ordRat_fixedFieldOf_decompGroup`](27-ordRat_fixedFieldOf_decompGroup.md) | lemma | 660–677 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_isFrob`](28-exists_isFrob.md) | lemma | 680–688 | — | — | ⬜ | *not described yet* |
| 29 | [`ordRat_eq_zero_iff`](29-ordRat_eq_zero_iff.md) | lemma | 691–698 | — | — | ⬜ | *not described yet* |
| 30 | [`ordRat_nonneg_iff`](30-ordRat_nonneg_iff.md) | lemma | 701–719 | — | — | ⬜ | *not described yet* |
| 31 | [`ordRat_ofBase`](31-ordRat_ofBase.md) | lemma | 722–747 | — | — | ⬜ | *not described yet* |
| 32 | [`ordRat_smul`](32-ordRat_smul.md) | lemma | 750–774 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_ordRat_eq_intCast`](33-exists_ordRat_eq_intCast.md) | lemma | 777–783 | — | — | ⬜ | *not described yet* |
| 34 | [`ramification_in_tower`](34-ramification_in_tower.md) | lemma | 786–850 | — | — | ⬜ | *not described yet* |
| 35 | [`ramificationIdx_eq_one_of_inertiaGroup_le`](35-ramificationIdx_eq_one_of_inertiaGroup_le.md) | lemma | 853–860 | — | — | ⬜ | *not described yet* |
| 36 | [`relIndex_decompGroup_eq`](36-relIndex_decompGroup_eq.md) | lemma | 863–872 | — | — | ⬜ | *not described yet* |
| 37 | [`decompGroup_le`](37-decompGroup_le.md) | lemma | 875–903 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/LocalFields.lean`](../LocalFields.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/AxTheorem.lean`](../../../PadicHodge/PeriodRings/AxTheorem.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean`](../../../GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/Basic.lean`](../../../PadicHodge/Crystalline/Basic.lean/README.md)
<!-- /frag:index -->
