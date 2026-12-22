<!-- frag:readme file src/Lib/Adelic/AutomorphicForms/Cuspidality.lean -->
# `src/Lib/Adelic/AutomorphicForms/Cuspidality.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1014 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [Cuspidality.lean](../../../../../../src/Lib/Adelic/AutomorphicForms/Cuspidality.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–77 | — | — | ⬜ | *not described yet* |
| 2 | [`cuspConst`](02-cuspConst.md) | def | 80–86 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `one_le_cuspConst`, `Reduction.IsIntBounded.mono`](03-one_le_cuspConst-and-1-more.md) | theorems | 89–100 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `adelicCoords`, `radical`, `RadicalCovered`](04-adelicCoords-and-2-more.md) | definitions | 103–121 | — | — | ⬜ | *not described yet* |
| 5 | [`CuspFrame`](05-CuspFrame.md) | structure | 124–153 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `adelicCoords_gram`, `adelicCoords_gram_eq_zero`, `adelicCoords_injective`, `adelicCoords_evalInf_ne_zero`, `isIntBounded_adelicCoords`, `ratEmbed_move`](06-adelicCoords_gram-and-5-more.md) | theorems | 156–193 | — | — | ⬜ | *not described yet* |
| 7 | [`mem_dilationGroup_of_ratEmbed_mem_radical`](07-mem_dilationGroup_of_ratEmbed_mem_radical.md) | lemma | 196–212 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_le_rev_and_mul_rev_lt`](08-exists_le_rev_and_mul_rev_lt.md) | lemma | 215–232 | — | — | ⬜ | *not described yet* |
| 9 | [`rank_of_apply_min`](09-rank_of_apply_min.md) | lemma | 235–247 | — | — | ⬜ | *not described yet* |
| 10 | [`Space.exists_basis_prod_norm_le`](10-Space.exists_basis_prod_norm_le.md) | lemma | 250–273 | — | — | ⬜ | *not described yet* |
| 11 | [`Space.one_le_norm_mul_of_span_eq_top`](11-Space.one_le_norm_mul_of_span_eq_top.md) | lemma | 276–290 | — | — | ⬜ | *not described yet* |
| 12 | [`Space.nonempty_cuspFrame`](12-Space.nonempty_cuspFrame.md) | lemma | 293–365 | — | — | ⬜ | *not described yet* |
| 13 | [`dist_le_and_mem_principalLevel_of_adeleMatrix_eq`](13-dist_le_and_mem_principalLevel_of_adeleMatrix_eq.md) | lemma | 368–397 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_isIntBounded_sub_map`](14-exists_isIntBounded_sub_map.md) | lemma | 400–413 | — | — | ⬜ | *not described yet* |
| 15 | [`Space.adelicCoords_mul_add_mul_eq_one`](15-Space.adelicCoords_mul_add_mul_eq_one.md) | lemma | 416–426 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `Space.map_radicalElem`, `Space.mem_Gamma_of_adeleMatrix_eq_radicalElem`](16-Space.map_radicalElem-and-1-more.md) | theorems | 429–444 | — | — | ⬜ | *not described yet* |
| 17 | [`Space.exists_mem_Gamma_adeleMatrix_mul_eq_radicalElem`](17-Space.exists_mem_Gamma_adeleMatrix_mul_eq_radicalElem.md) | lemma | 447–473 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_orthogonal_one_sub`](18-exists_orthogonal_one_sub.md) | lemma | 476–484 | — | — | ⬜ | *not described yet* |
| 19 | [`Space.isCocompact_radical`](19-Space.isCocompact_radical.md) | theorem | 487–527 | — | — | ⬜ | *not described yet* |
| 20 | [`Space.CuspFrame.radicalCovered`](20-Space.CuspFrame.radicalCovered.md) | lemma | 530–573 | — | — | ⬜ | *not described yet* |
| 21 | [`Space.exists_cuspFrame`](21-Space.exists_cuspFrame.md) | theorem | 576–599 | — | — | ⬜ | *not described yet* |
| 22 | [`Space.norm_le_of_oscillation`](22-Space.norm_le_of_oscillation.md) | theorem | 602–630 | — | — | ⬜ | *not described yet* |
| 23 | [`Space.IsCuspidal`](23-Space.IsCuspidal.md) | structure | 633–646 | — | — | ⬜ | *not described yet* |
| 24 | [`Space.fixesLeft_move`](24-Space.fixesLeft_move.md) | lemma | 649–654 | — | — | ⬜ | *not described yet* |
| 25 | [`Space.IsForm.isCuspidal`](25-Space.IsForm.isCuspidal.md) | theorem | 657–675 | — | — | ⬜ | *not described yet* |
| 26 | [`Space.IsCuspidal.norm_le_of_firstMinimum_lt`](26-Space.IsCuspidal.norm_le_of_firstMinimum_lt.md) | theorem | 678–701 | — | — | ⬜ | *not described yet* |
| 27 | [`Space.IsForm.norm_le_of_firstMinimum_lt`](27-Space.IsForm.norm_le_of_firstMinimum_lt.md) | theorem | 704–717 | — | — | ⬜ | *not described yet* |
| 28 | [`dist_conj_one_le`](28-dist_conj_one_le.md) | lemma | 720–748 | — | — | ⬜ | *not described yet* |
| 29 | [`prod_opNorm_mul_le`](29-prod_opNorm_mul_le.md) | lemma | 751–758 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_norm_sub_le_half`](30-exists_norm_sub_le_half.md) | lemma | 761–796 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_norm_le_of_radicalCovered`](31-exists_norm_le_of_radicalCovered.md) | theorem | 799–853 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_cuspFrame_of_height`](32-exists_cuspFrame_of_height.md) | theorem | 856–878 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_norm_mul_height_pow_le`](33-exists_norm_mul_height_pow_le.md) | theorem | 881–917 | — | — | ⬜ | *not described yet* |
| 34 | [`IsForm.mem_rapidFunctions`](34-IsForm.mem_rapidFunctions.md) | theorem | 920–932 | — | — | ⬜ | *not described yet* |
| 35 | [`finite_levelSpace`](35-finite_levelSpace.md) | theorem | 935–972 | — | — | ⬜ | *not described yet* |
| 36 | [`isForm_realConv`](36-isForm_realConv.md) | theorem | 975–1014 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/SemilocalProducts.lean`](../../Adeles/SemilocalProducts.lean/README.md) · [`src/Lib/Adelic/AutomorphicForms/UnipotentRadical.lean`](../UnipotentRadical.lean/README.md) · [`src/Lib/Weil/Construction/AdelicRepresentation.lean`](../../../Weil/Construction/AdelicRepresentation.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeGL.lean`](../../../Weil/Unramified/HeckeGL.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/Convergence.lean`](../../TraceFormula/Convergence.lean/README.md) · [`src/Lib/Weil/Lift.lean`](../../../Weil/Lift.lean/README.md)
<!-- /frag:index -->
