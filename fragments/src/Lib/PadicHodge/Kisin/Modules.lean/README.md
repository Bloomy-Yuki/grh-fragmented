<!-- frag:readme file src/Lib/PadicHodge/Kisin/Modules.lean -->
# `src/Lib/PadicHodge/Kisin/Modules.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 831 · **Fragments:** 43 · **Reviewed:** 0/43 · **Source:** [Modules.lean](../../../../../../src/Lib/PadicHodge/Kisin/Modules.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–85 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance : SMulCommClass ℤ_[p] Ainf WittCFlat`, `saturateBy`](02-instance-SMulCommClass-Z_-p-Ainf-WittCFlat-and-1-more.md) | definitions | 88–99 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `mem_saturateBy_of_mem`, `mem_saturateBy_of_smul`](03-mem_saturateBy_of_mem-and-1-more.md) | theorems | 102–113 | — | — | ⬜ | *not described yet* |
| 4 | [`saturateBy_induction`](04-saturateBy_induction.md) | lemma | 116–129 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `Letter`, `instance : Fintype Letter`, `instance : Invertible (card Letter : ℤ_[p])`, `letterFrob`, `letterTeich`, `LetterRoot`](05-Letter-and-5-more.md) | definitions | 132–165 | — | — | ⬜ | *not described yet* |
| 6 | [`Coeffs`](06-Coeffs.md) | structure | 168–178 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : CoeSort Coeffs Type`](07-instance-CoeSort-Coeffs-Type.md) | instance | 181–185 | — | — | ⬜ | *not described yet* |
| 8 | [`JumpLattice`](08-JumpLattice.md) | structure | 188–201 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `Letter.stepBack`, `stdOrders`, `Ambient`, `wittMap`, `ainfLattice`, `Functional`, `forms`](09-Letter.stepBack-and-6-more.md) | definitions | 204–244 | — | — | ⬜ | *not described yet* |
| 10 | [`frobGroup_smul_smul`](10-frobGroup_smul_smul.md) | lemma | 247–249 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `semilinearAct`, `kisinAinf`, `crysForms`](11-semilinearAct-and-2-more.md) | definitions | 252–277 | — | — | ⬜ | *not described yet* |
| 12 | [`valueFieldPoints`](12-valueFieldPoints.md) | def | 280–292 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `kisinModule`, `frobKisinAinf`, `kisinLocAinf`, `kisinLoc`, `Hom`, `Hom.wittMap`, `mulZeta`, `letterOp`, `letterPart`, `letterProj`](13-kisinModule-and-9-more.md) | definitions | 295–346 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `formsOfType`, `jumpMultiplicity`, `fracSpan`, `jumpBound`](14-formsOfType-and-3-more.md) | definitions | 349–371 | — | — | ⬜ | *not described yet* |
| 15 | [`valueAt`](15-valueAt.md) | def | 374–384 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `Hom.wittMap_smul`, `wittMap_mem_ainfLattice`, `Hom.comp_wittMap_mem_forms`](16-Hom.wittMap_smul-and-2-more.md) | theorems | 387–424 | — | — | ⬜ | *not described yet* |
| 17 | [`Hom.wittMap_mem_kisinAinf`](17-Hom.wittMap_mem_kisinAinf.md) | lemma | 427–439 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `Hom.wittMap_mem_kisinModule`, `Hom.wittMap_mem_frobKisinAinf`](18-Hom.wittMap_mem_kisinModule-and-1-more.md) | theorems | 442–452 | — | — | ⬜ | *not described yet* |
| 19 | [`letterOp_pow_mk`](19-letterOp_pow_mk.md) | lemma | 455–466 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `mem_letterPart_iff_mulZeta`, `smul_eq_val_smul`, `Hom.wittMap_letterProj`](20-mem_letterPart_iff_mulZeta-and-2-more.md) | theorems | 469–484 | — | — | ⬜ | *not described yet* |
| 21 | [`smul_letterProj`](21-smul_letterProj.md) | lemma | 487–495 | — | — | ⬜ | *not described yet* |
| 22 | [`gal_smul_letterProj`](22-gal_smul_letterProj.md) | lemma | 498–505 | — | — | ⬜ | *not described yet* |
| 23 | [`phi_pow_smul_letterTeich`](23-phi_pow_smul_letterTeich.md) | lemma | 508–515 | — | — | ⬜ | *not described yet* |
| 24 | [`letterProj_mem_letterPart`](24-letterProj_mem_letterPart.md) | lemma | 518–530 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_letterPart_iff_letterProj`](25-mem_letterPart_iff_letterProj.md) | lemma | 533–542 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `gal_smul_mem_letterPart`, `phi_pow_smul_mem_letterPart_iff`, `frobKisinAinf_zero`, `frobEUnit_pow_smul`](26-gal_smul_mem_letterPart-and-3-more.md) | theorems | 545–569 | — | — | ⬜ | *not described yet* |
| 27 | [`finrank_wittFq`](27-finrank_wittFq.md) | lemma | 572–582 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `zTauUnit_smul`, `frobEUnit_smul`](28-zTauUnit_smul-and-1-more.md) | theorems | 585–589 | — | — | ⬜ | *not described yet* |
| 29 | [`basisValues`](29-basisValues.md) | def | 592–596 | — | — | ⬜ | *not described yet* |
| 30 | [`ainfLattice_eq_span_basis`](30-ainfLattice_eq_span_basis.md) | lemma | 599–607 | — | — | ⬜ | *not described yet* |
| 31 | [`apply_eq_of_mem_fracSpan`](31-apply_eq_of_mem_fracSpan.md) | lemma | 610–623 | — | — | ⬜ | *not described yet* |
| 32 | [`inr_smul`](32-inr_smul.md) | lemma | 626–628 | — | — | ⬜ | *not described yet* |
| 33 | [`conjForm`](33-conjForm.md) | def | 631–635 | — | — | ⬜ | *not described yet* |
| 34 | [`form_gal_smul`](34-form_gal_smul.md) | lemma | 638–647 | — | — | ⬜ | *not described yet* |
| 35 | [`smul_mem_ainfLattice`](35-smul_mem_ainfLattice.md) | lemma | 650–652 | — | — | ⬜ | *not described yet* |
| 36 | [`smul_mem_fracSpan`](36-smul_mem_fracSpan.md) | lemma | 655–664 | — | — | ⬜ | *not described yet* |
| 37 | [`valueAt_frobEUnit_zpow_smul`](37-valueAt_frobEUnit_zpow_smul.md) | lemma | 667–681 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `mk_one_mem_ainfLattice`, `letterProj_mk_mem_ainfLattice`](38-mk_one_mem_ainfLattice-and-1-more.md) | theorems | 684–691 | — | — | ⬜ | *not described yet* |
| 39 | [`comp_letterProj_mem_forms`](39-comp_letterProj_mem_forms.md) | lemma | 694–701 | — | — | ⬜ | *not described yet* |
| 40 | [`valueAt_comp_wittMap`](40-valueAt_comp_wittMap.md) | lemma | 704–705 | — | — | ⬜ | *not described yet* |
| 41 | [`sum_letterProj`](41-sum_letterProj.md) | lemma | 708–734 | — | — | ⬜ | *not described yet* |
| 42 | [`exists_span_formsOfType_mod_pred`](42-exists_span_formsOfType_mod_pred.md) | lemma | 737–811 | — | — | ⬜ | *not described yet* |
| 43 | [`formsOfType_subset_pred_of_notMem`](43-formsOfType_subset_pred_of_notMem.md) | lemma | 814–831 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/LocalDuality/CrystallineDuality.lean`](../../../ClassField/LocalDuality/CrystallineDuality.lean/README.md) · [`src/Lib/PadicHodge/ArtinSchreierSequence.lean`](../../ArtinSchreierSequence.lean/README.md) · [`src/Lib/PadicHodge/Kisin/KummerChartDeRham.lean`](../KummerChartDeRham.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/Kisin/FrameTheorem.lean`](../FrameTheorem.lean/README.md)
<!-- /frag:index -->
