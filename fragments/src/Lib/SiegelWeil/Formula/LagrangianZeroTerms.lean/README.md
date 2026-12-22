<!-- frag:readme file src/Lib/SiegelWeil/Formula/LagrangianZeroTerms.lean -->
# `src/Lib/SiegelWeil/Formula/LagrangianZeroTerms.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1032 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [LagrangianZeroTerms.lean](../../../../../../src/Lib/SiegelWeil/Formula/LagrangianZeroTerms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–71 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `CompleteSplitting`, `splitWeil`, `Lagrangian`](02-CompleteSplitting-and-2-more.md) | definitions | 74–91 | — | — | ⬜ | *not described yet* |
| 3 | [`homSlice_zero`](03-homSlice_zero.md) | lemma | 94–98 | — | — | ⬜ | *not described yet* |
| 4 | [`forall_colSpan_dot_eq_zero_iff`](04-forall_colSpan_dot_eq_zero_iff.md) | lemma | 101–110 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_mulVec_add_mulVec_of_orthogonal`](05-exists_mulVec_add_mulVec_of_orthogonal.md) | lemma | 113–131 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `mixedValue`, `CompleteSplitting.lagrangian`](06-mixedValue-and-1-more.md) | definitions | 134–146 | — | — | ⬜ | *not described yet* |
| 7 | [`Lagrangian.eq_of_le`](07-Lagrangian.eq_of_le.md) | lemma | 149–152 | — | — | ⬜ | *not described yet* |
| 8 | [`Lagrangian.exists_completeSplitting`](08-Lagrangian.exists_completeSplitting.md) | lemma | 155–182 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `Lagrangian.completeSplitting`, `Lagrangian.numPlanes`, `Lagrangian.chosenSplitting`](09-Lagrangian.completeSplitting-and-2-more.md) | definitions | 185–201 | — | — | ⬜ | *not described yet* |
| 10 | [`Lagrangian.lagrangian_chosenSplitting`](10-Lagrangian.lagrangian_chosenSplitting.md) | lemma | 204–206 | — | — | ⬜ | *not described yet* |
| 11 | [`Lagrangian.zeroTerm`](11-Lagrangian.zeroTerm.md) | def | 209–213 | — | — | ⬜ | *not described yet* |
| 12 | [`zeroTerm_lagrangian_eq_theta`](12-zeroTerm_lagrangian_eq_theta.md) | lemma | 216–232 | — | — | ⬜ | *not described yet* |
| 13 | [`isometrySplitting`](13-isometrySplitting.md) | def | 235–238 | — | — | ⬜ | *not described yet* |
| 14 | [`zeroTerm_isometrySplitting`](14-zeroTerm_isometrySplitting.md) | lemma | 241–253 | — | — | ⬜ | *not described yet* |
| 15 | [`zeroTerm_lagrangian_isometrySplitting_comp`](15-zeroTerm_lagrangian_isometrySplitting_comp.md) | lemma | 256–263 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_isometry_orthogonal`](16-exists_isometry_orthogonal.md) | lemma | 266–285 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_comap_iff_forall_dot_eq_zero`](17-mem_comap_iff_forall_dot_eq_zero.md) | lemma | 288–304 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_lagrangian_equiv_containing`](18-exists_lagrangian_equiv_containing.md) | lemma | 307–343 | — | — | ⬜ | *not described yet* |
| 19 | [`mixedValue_splitWeil_levi`](19-mixedValue_splitWeil_levi.md) | lemma | 346–361 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `mixedValue_splitWeil`, `hasSum_mixedValue_theta_splitWeil`](20-mixedValue_splitWeil-and-1-more.md) | theorems | 364–377 | — | — | ⬜ | *not described yet* |
| 21 | [`normalisedTorus`](21-normalisedTorus.md) | def | 380–385 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `normalisedTorus_zero`, `norm_mixedValue_normalisedTorus`](22-normalisedTorus_zero-and-1-more.md) | theorems | 388–401 | — | — | ⬜ | *not described yet* |
| 23 | [`theta_normalisedTorus_le`](23-theta_normalisedTorus_le.md) | lemma | 404–471 | — | — | ⬜ | *not described yet* |
| 24 | [`norm_zeroTerm_parabolic_mul`](24-norm_zeroTerm_parabolic_mul.md) | lemma | 474–509 | — | — | ⬜ | *not described yet* |
| 25 | [`_root_.New.Space.Splitting.exists_slice_omega_vacElem_of_isEmpty`](25-_root_.New.Space.Splitting.exists_slice_omega_vacElem_of_isE.md) | lemma | 512–553 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_zeroTerm_vacElem_pos`](26-norm_zeroTerm_vacElem_pos.md) | lemma | 556–575 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_ideleAbs_le_of_isCompact`](27-exists_ideleAbs_le_of_isCompact.md) | lemma | 578–590 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_zeroTerm_normalisedTorus_le`](28-exists_zeroTerm_normalisedTorus_le.md) | lemma | 593–661 | — | — | ⬜ | *not described yet* |
| 29 | [`New.SiegelWeil.prod_mul_prod_lt_prod_one_add_pow`](29-New.SiegelWeil.prod_mul_prod_lt_prod_one_add_pow.md) | lemma | 664–705 | — | — | ⬜ | *not described yet* |
| 30 | [Short definitions: `New.SiegelWeil.transferWeight`, `New.SiegelWeil.transferPoint`](30-New.SiegelWeil.transferWeight-and-1-more.md) | definitions | 708–728 | — | — | ⬜ | *not described yet* |
| 31 | [`New.SiegelWeil.norm_qPochhammer_mul_norm_eq_norm_sum`](31-New.SiegelWeil.norm_qPochhammer_mul_norm_eq_norm_sum.md) | lemma | 731–766 | — | — | ⬜ | *not described yet* |
| 32 | [`New.SiegelWeil.norm_qPochhammer_neg`](32-New.SiegelWeil.norm_qPochhammer_neg.md) | lemma | 769–773 | — | — | ⬜ | *not described yet* |
| 33 | [`New.SiegelWeil.norm_transferWeight`](33-New.SiegelWeil.norm_transferWeight.md) | lemma | 776–795 | — | — | ⬜ | *not described yet* |
| 34 | [`New.SiegelWeil.sum_norm_transferWeight_lt`](34-New.SiegelWeil.sum_norm_transferWeight_lt.md) | lemma | 798–820 | — | — | ⬜ | *not described yet* |
| 35 | [`New.SiegelWeil.exists_zeroTerm_omega_schrodingerOp_eq_smul`](35-New.SiegelWeil.exists_zeroTerm_omega_schrodingerOp_eq_smul.md) | lemma | 823–855 | — | — | ⬜ | *not described yet* |
| 36 | [`New.SiegelWeil.exists_zeroTerm_transferPoint_eq`](36-New.SiegelWeil.exists_zeroTerm_transferPoint_eq.md) | lemma | 858–919 | — | — | ⬜ | *not described yet* |
| 37 | [`New.SiegelWeil.sum_norm_mul_norm_zeroTerm_le`](37-New.SiegelWeil.sum_norm_mul_norm_zeroTerm_le.md) | lemma | 922–959 | — | — | ⬜ | *not described yet* |
| 38 | [`New.SiegelWeil.eq_zero_of_le_tsum_zeroTerm`](38-New.SiegelWeil.eq_zero_of_le_tsum_zeroTerm.md) | lemma | 962–1032 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/MixedModel.lean`](../../../Weil/DualPair/MixedModel.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeTransfer.lean`](../../../Weil/Unramified/HeckeTransfer.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Formula/StrongApproximation.lean`](../StrongApproximation.lean/README.md) · [`src/Lib/SiegelWeil/Formula/WeilRange.lean`](../WeilRange.lean/README.md) · [`src/New/OneLift/FalseLifts/HyperbolicPlaneStep.lean`](../../../../New/OneLift/FalseLifts/HyperbolicPlaneStep.lean/README.md)
<!-- /frag:index -->
