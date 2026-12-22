<!-- frag:readme file src/New/UpperBound/Seesaw/AdmissibleCombinations.lean -->
# `src/New/UpperBound/Seesaw/AdmissibleCombinations.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 968 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [AdmissibleCombinations.lean](../../../../../../src/New/UpperBound/Seesaw/AdmissibleCombinations.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–73 | — | — | ⬜ | *not described yet* |
| 2 | [`gradedLatticeBasis`](02-gradedLatticeBasis.md) | def | 76–87 | — | — | ⬜ | *not described yet* |
| 3 | [`Grading.SpansLattice`](03-Grading.SpansLattice.md) | def | 90–95 | — | — | ⬜ | *not described yet* |
| 4 | [`integralAway`](04-integralAway.md) | def | 98–110 | — | — | ⬜ | *not described yet* |
| 5 | [`IsAdmissibleCoeffs`](05-IsAdmissibleCoeffs.md) | structure | 113–124 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `weightedTranslations`, `translations`](06-weightedTranslations-and-1-more.md) | definitions | 127–145 | — | — | ⬜ | *not described yet* |
| 7 | [`IsSplitSquarefree`](07-IsSplitSquarefree.md) | structure | 148–163 | — | — | ⬜ | *not described yet* |
| 8 | [`gluedGram`](08-gluedGram.md) | def | 166–188 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `eq_rev_iff_of_odd`, `ne_rev_of_not_odd`, `map_gluedGram`](09-eq_rev_iff_of_odd-and-2-more.md) | theorems | 191–202 | — | — | ⬜ | *not described yet* |
| 10 | [`gluedGram_mul_eq_one`](10-gluedGram_mul_eq_one.md) | lemma | 205–227 | — | — | ⬜ | *not described yet* |
| 11 | [`map_gradedGram`](11-map_gradedGram.md) | lemma | 230–233 | — | — | ⬜ | *not described yet* |
| 12 | [`isHermitian_map_gradedGram_natCast`](12-isHermitian_map_gradedGram_natCast.md) | lemma | 236–249 | — | — | ⬜ | *not described yet* |
| 13 | [`gram_gradedLatticeBasis_eq_gluedGram`](13-gram_gradedLatticeBasis_eq_gluedGram.md) | lemma | 252–306 | — | — | ⬜ | *not described yet* |
| 14 | [`isUnimodular_gradedLatticeBasis_gram`](14-isUnimodular_gradedLatticeBasis_gram.md) | lemma | 309–337 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `stringSign`, `stringFrame`](15-stringSign-and-1-more.md) | definitions | 340–351 | — | — | ⬜ | *not described yet* |
| 16 | [`gram_stringFrame_eq_signMatrix`](16-gram_stringFrame_eq_signMatrix.md) | lemma | 354–410 | — | — | ⬜ | *not described yet* |
| 17 | [`conjTranspose_stringFrame_one_mul_self`](17-conjTranspose_stringFrame_one_mul_self.md) | lemma | 413–418 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_conjTranspose_mul_gradedGram_mul_eq_signMatrix`](18-exists_conjTranspose_mul_gradedGram_mul_eq_signMatrix.md) | lemma | 421–446 | — | — | ⬜ | *not described yet* |
| 19 | [`Seesaw.div_mem_integralAway`](19-Seesaw.div_mem_integralAway.md) | lemma | 449–466 | — | — | ⬜ | *not described yet* |
| 20 | [`Seesaw.localLevel_le_integralAbove_of_coprime`](20-Seesaw.localLevel_le_integralAbove_of_coprime.md) | lemma | 469–475 | — | — | ⬜ | *not described yet* |
| 21 | [`Parameters.norm_finMultiplier_eq_one`](21-Parameters.norm_finMultiplier_eq_one.md) | lemma | 478–495 | — | — | ⬜ | *not described yet* |
| 22 | [`AutChar.HasWeight.norm_apply_detFin_eq_one`](22-AutChar.HasWeight.norm_apply_detFin_eq_one.md) | lemma | 498–519 | — | — | ⬜ | *not described yet* |
| 23 | [`New.Seesaw.IsAdmissibleCombination`](23-New.Seesaw.IsAdmissibleCombination.md) | def | 522–539 | — | — | ⬜ | *not described yet* |
| 24 | [`of_sum`](24-of_sum.md) | lemma | 542–556 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `smul_single`, `single`](25-smul_single-and-1-more.md) | theorems | 559–572 | — | — | ⬜ | *not described yet* |
| 26 | [`bind`](26-bind.md) | lemma | 575–617 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `bind_one`, `map`, `smul`](27-bind_one-and-2-more.md) | theorems | 620–642 | — | — | ⬜ | *not described yet* |
| 28 | [`smul_of_eq_zero_or_isOfFinOrder`](28-smul_of_eq_zero_or_isOfFinOrder.md) | lemma | 645–652 | — | — | ⬜ | *not described yet* |
| 29 | [`of_eq_isOfFinOrder_smul`](29-of_eq_isOfFinOrder_smul.md) | lemma | 655–662 | — | — | ⬜ | *not described yet* |
| 30 | [`map_bilinear`](30-map_bilinear.md) | lemma | 665–681 | — | — | ⬜ | *not described yet* |
| 31 | [`smul_mem`](31-smul_mem.md) | lemma | 684–693 | — | — | ⬜ | *not described yet* |
| 32 | [`normUnit_smul`](32-normUnit_smul.md) | lemma | 696–723 | — | — | ⬜ | *not described yet* |
| 33 | [`New.Seesaw.IsAdmissibleCombination.pure`](33-New.Seesaw.IsAdmissibleCombination.pure.md) | lemma | 726–766 | — | — | ⬜ | *not described yet* |
| 34 | [`New.Seesaw.isAdmissibleCombination_weil_vacElem`](34-New.Seesaw.isAdmissibleCombination_weil_vacElem.md) | lemma | 769–832 | — | — | ⬜ | *not described yet* |
| 35 | [`card_residueRing_pi_dvd`](35-card_residueRing_pi_dvd.md) | lemma | 835–859 | — | — | ⬜ | *not described yet* |
| 36 | [`star_idem_smul_mem_translations`](36-star_idem_smul_mem_translations.md) | lemma | 862–887 | — | — | ⬜ | *not described yet* |
| 37 | [`isAdmissibleCombination_schrodingerOp_of_reduction`](37-isAdmissibleCombination_schrodingerOp_of_reduction.md) | lemma | 890–943 | — | — | ⬜ | *not described yet* |
| 38 | [`isAdmissibleCombination_schrodingerOp`](38-isAdmissibleCombination_schrodingerOp.md) | lemma | 946–968 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean`](../../../../Lib/Adelic/AutomorphicForms/PAdicGauge.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/AlgebraicValues.lean`](../../../../Lib/ClassField/HeckeCharacter/AlgebraicValues.lean/README.md) · [`src/Lib/General/LinearAlgebra/TensorChains.lean`](../../../../Lib/General/LinearAlgebra/TensorChains.lean/README.md) · [`src/Lib/Weil/DualPair/WeilAction.lean`](../../../../Lib/Weil/DualPair/WeilAction.lean/README.md)

**Used by files:** [`src/New/Derivatives/Vacuum/JetIntegrality.lean`](../../../Derivatives/Vacuum/JetIntegrality.lean/README.md) · [`src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean`](../../Kernels/JetConjugatesAndBounds.lean/README.md) · [`src/New/UpperBound/Objects/Columns.lean`](../../Objects/Columns.lean/README.md) · [`src/New/UpperBound/Seesaw/GluedLevel.lean`](../GluedLevel.lean/README.md) · [`src/New/UpperBound/Seesaw/StandardLines.lean`](../StandardLines.lean/README.md)
<!-- /frag:index -->
