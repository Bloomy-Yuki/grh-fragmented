<!-- frag:readme file src/Lib/Weil/Construction/VacuumProjections.lean -->
# `src/Lib/Weil/Construction/VacuumProjections.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1077 · **Fragments:** 55 · **Reviewed:** 0/55 · **Source:** [VacuumProjections.lean](../../../../../../src/Lib/Weil/Construction/VacuumProjections.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–78 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `heisenbergRep_left_rho`, `heisenbergRep_right_rho`, `rho_finVec_rho_finVec`](02-heisenbergRep_left_rho-and-2-more.md) | theorems | 81–103 | — | — | ⬜ | *not described yet* |
| 3 | [`finHeisenbergOp_finHeisenbergOp`](03-finHeisenbergOp_finHeisenbergOp.md) | lemma | 106–119 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `dataInner_finHeisenbergOp`, `semichar_ne_zero`, `exists_isOfFinOrder_finHeisenbergOp_eq_smul_rho`, `finHeisenbergOp_eq_rho_of_dotProduct_self_eq_zero`, `rho_swap`](04-dataInner_finHeisenbergOp-and-4-more.md) | theorems | 122–157 | — | — | ⬜ | *not described yet* |
| 5 | [`rho_integrated`](05-rho_integrated.md) | lemma | 160–167 | — | — | ⬜ | *not described yet* |
| 6 | [`integrated_realHeisenbergOp`](06-integrated_realHeisenbergOp.md) | lemma | 170–175 | — | — | ⬜ | *not described yet* |
| 7 | [`rho_integrated_realCoord`](07-rho_integrated_realCoord.md) | lemma | 178–191 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `exists_rho_integrated_eq`, `_root_.New.mulVec_finVec`, `adeleMatrix_map_snd`, `omega_finHeisenbergOp`, `idem_univ`](08-exists_rho_integrated_eq-and-4-more.md) | theorems | 194–229 | — | — | ⬜ | *not described yet* |
| 9 | [`_root_.New.Gf.mulVec_mem_integralBox`](09-_root_.New.Gf.mulVec_mem_integralBox.md) | lemma | 232–248 | — | — | ⬜ | *not described yet* |
| 10 | [`map_projOn_eq_integral`](10-map_projOn_eq_integral.md) | lemma | 251–265 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `projOn_eq_integral`, `map_projOn`](11-projOn_eq_integral-and-1-more.md) | theorems | 268–285 | — | — | ⬜ | *not described yet* |
| 12 | [`projOn_rho`](12-projOn_rho.md) | lemma | 288–303 | — | — | ⬜ | *not described yet* |
| 13 | [`projOn_integrated`](13-projOn_integrated.md) | lemma | 306–310 | — | — | ⬜ | *not described yet* |
| 14 | [`integrated_integrated`](14-integrated_integrated.md) | lemma | 313–329 | — | — | ⬜ | *not described yet* |
| 15 | [`omega_integrated`](15-omega_integrated.md) | lemma | 332–366 | — | — | ⬜ | *not described yet* |
| 16 | [`dataInner_vacElem_smul_vacElem`](16-dataInner_vacElem_smul_vacElem.md) | lemma | 369–386 | — | — | ⬜ | *not described yet* |
| 17 | [`integrated_finHeisenbergOp`](17-integrated_finHeisenbergOp.md) | lemma | 389–393 | — | — | ⬜ | *not described yet* |
| 18 | [`finHeisenbergOp_comm`](18-finHeisenbergOp_comm.md) | lemma | 396–408 | — | — | ⬜ | *not described yet* |
| 19 | [`finHeisenbergOp_add`](19-finHeisenbergOp_add.md) | lemma | 411–420 | — | — | ⬜ | *not described yet* |
| 20 | [`map_projOn_eq_const`](20-map_projOn_eq_const.md) | lemma | 423–429 | — | — | ⬜ | *not described yet* |
| 21 | [`finHeisenbergOp_projOn`](21-finHeisenbergOp_projOn.md) | lemma | 432–446 | — | — | ⬜ | *not described yet* |
| 22 | [`dataInner_projOn`](22-dataInner_projOn.md) | lemma | 449–466 | — | — | ⬜ | *not described yet* |
| 23 | [`val_eq_dataInner_rho_vacElem`](23-val_eq_dataInner_rho_vacElem.md) | lemma | 469–472 | — | — | ⬜ | *not described yet* |
| 24 | [`dataInner_finHeisenbergOp_vacElem_vacElem`](24-dataInner_finHeisenbergOp_vacElem_vacElem.md) | lemma | 475–494 | — | — | ⬜ | *not described yet* |
| 25 | [`finHeisenbergOp_vacElem`](25-finHeisenbergOp_vacElem.md) | lemma | 497–510 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `projOn_vacElem`, `projReal_vacElem`, `dataInner_omega_left`](26-projOn_vacElem-and-2-more.md) | theorems | 513–527 | — | — | ⬜ | *not described yet* |
| 27 | [`boxIndicator_eq_integral_selfDualAddChar`](27-boxIndicator_eq_integral_selfDualAddChar.md) | lemma | 530–541 | — | — | ⬜ | *not described yet* |
| 28 | [`projOn_finHeisenbergOp`](28-projOn_finHeisenbergOp.md) | lemma | 544–554 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_rho_vacElem_eq_integrated`](29-exists_rho_vacElem_eq_integrated.md) | lemma | 557–564 | — | — | ⬜ | *not described yet* |
| 30 | [`projOn_finHeisenbergOp_vacElem`](30-projOn_finHeisenbergOp_vacElem.md) | lemma | 567–575 | — | — | ⬜ | *not described yet* |
| 31 | [`dataInner_finHeisenbergOp_vacElem_eq_zero_of_sub_notMem`](31-dataInner_finHeisenbergOp_vacElem_eq_zero_of_sub_notMem.md) | lemma | 578–594 | — | — | ⬜ | *not described yet* |
| 32 | [`dataInner_finHeisenbergOp_rep_vacElem`](32-dataInner_finHeisenbergOp_rep_vacElem.md) | lemma | 597–609 | — | — | ⬜ | *not described yet* |
| 33 | [`projOn_val`](33-projOn_val.md) | lemma | 612–621 | — | — | ⬜ | *not described yet* |
| 34 | [`projOn_empty`](34-projOn_empty.md) | lemma | 624–626 | — | — | ⬜ | *not described yet* |
| 35 | [`projOn_union`](35-projOn_union.md) | lemma | 629–639 | — | — | ⬜ | *not described yet* |
| 36 | [`projOn_projOn`](36-projOn_projOn.md) | lemma | 642–645 | — | — | ⬜ | *not described yet* |
| 37 | [`omega_projOn`](37-omega_projOn.md) | lemma | 648–682 | — | — | ⬜ | *not described yet* |
| 38 | [`map_eq_zero_of_map_integrated_eq_zero`](38-map_eq_zero_of_map_integrated_eq_zero.md) | lemma | 685–723 | — | — | ⬜ | *not described yet* |
| 39 | [`projOn_omega`](39-projOn_omega.md) | lemma | 726–769 | — | — | ⬜ | *not described yet* |
| 40 | [`omega_eq_self_of_mem_stdLevel`](40-omega_eq_self_of_mem_stdLevel.md) | lemma | 772–782 | — | — | ⬜ | *not described yet* |
| 41 | [`omega_vacElem`](41-omega_vacElem.md) | lemma | 785–792 | — | — | ⬜ | *not described yet* |
| 42 | [`finHeisenbergOp_mulVec_add_vacElem`](42-finHeisenbergOp_mulVec_add_vacElem.md) | lemma | 795–805 | — | — | ⬜ | *not described yet* |
| 43 | [`finHeisenbergOp_mulVec_out_vacElem`](43-finHeisenbergOp_mulVec_out_vacElem.md) | lemma | 808–820 | — | — | ⬜ | *not described yet* |
| 44 | [`omega_vacElem_sum`](44-omega_vacElem_sum.md) | lemma | 823–858 | — | — | ⬜ | *not described yet* |
| 45 | [`finitePart`](45-finitePart.md) | def | 861–882 | — | — | ⬜ | *not described yet* |
| 46 | [`vacElem_mem_finitePart`](46-vacElem_mem_finitePart.md) | lemma | 885–886 | — | — | ⬜ | *not described yet* |
| 47 | [`finHeisenbergOp_mem_finitePart`](47-finHeisenbergOp_mem_finitePart.md) | lemma | 889–901 | — | — | ⬜ | *not described yet* |
| 48 | [`span_finHeisenbergOp_rep_vacElem`](48-span_finHeisenbergOp_rep_vacElem.md) | lemma | 904–926 | — | — | ⬜ | *not described yet* |
| 49 | [`rho_finVec_mem_finitePart`](49-rho_finVec_mem_finitePart.md) | lemma | 929–931 | — | — | ⬜ | *not described yet* |
| 50 | [`projReal_eq_self_of_mem_finitePart`](50-projReal_eq_self_of_mem_finitePart.md) | lemma | 934–948 | — | — | ⬜ | *not described yet* |
| 51 | [`isLocallyConstant_rho_finVec`](51-isLocallyConstant_rho_finVec.md) | lemma | 951–981 | — | — | ⬜ | *not described yet* |
| 52 | [`projOn_mem_finitePart`](52-projOn_mem_finitePart.md) | lemma | 984–996 | — | — | ⬜ | *not described yet* |
| 53 | [`omega_mem_finitePart`](53-omega_mem_finitePart.md) | lemma | 999–1015 | — | — | ⬜ | *not described yet* |
| 54 | [`exists_eq_smul_omega_vacElem`](54-exists_eq_smul_omega_vacElem.md) | lemma | 1018–1036 | — | — | ⬜ | *not described yet* |
| 55 | [`eventually_omega_eq_self`](55-eventually_omega_eq_self.md) | lemma | 1039–1077 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Construction/AdelicRepresentation.lean`](../AdelicRepresentation.lean/README.md) · [`src/Lib/Weil/Fock/PolynomialVectors.lean`](../../Fock/PolynomialVectors.lean/README.md) · [`src/Lib/Weil/MixedModel/SchwartzBruhat.lean`](../../MixedModel/SchwartzBruhat.lean/README.md)

**Used by files:** [`src/Lib/Weil/Construction/ProductsAndTransport.lean`](../ProductsAndTransport.lean/README.md)
<!-- /frag:index -->
