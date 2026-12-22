<!-- frag:readme file src/Lib/General/Groups/CharacterTheory.lean -->
# `src/Lib/General/Groups/CharacterTheory.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 939 · **Fragments:** 46 · **Reviewed:** 0/46 · **Source:** [CharacterTheory.lean](../../../../../../src/Lib/General/Groups/CharacterTheory.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `finMean`, `classInner`, `groupAlgElem`, `IsChar`, `IsClassFunction`, `IsIrreducibleChar`](02-finMean-and-5-more.md) | definitions | 53–88 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `IsIrreducibleChar.isChar`, `IsIrreducibleChar.classInner_self`](03-IsIrreducibleChar.isChar-and-1-more.md) | theorems | 91–101 | — | — | ⬜ | *not described yet* |
| 4 | [`IsIrreducibleChar.mul_classInner_translate`](04-IsIrreducibleChar.mul_classInner_translate.md) | lemma | 104–113 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `finMean_eq`, `finMean_const_mul`, `finMean_sum`, `finMean_const`, `finMean_conj`, `finMean_equiv`, `finMean_prod`](05-finMean_eq-and-6-more.md) | theorems | 116–164 | — | — | ⬜ | *not described yet* |
| 6 | [`finMean_comp_surjective`](06-finMean_comp_surjective.md) | lemma | 167–178 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `IsChar.mul`, `isChar_monoidHom`](07-IsChar.mul-and-1-more.md) | theorems | 181–210 | — | — | ⬜ | *not described yet* |
| 8 | [`virtualChars`](08-virtualChars.md) | def | 213–222 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `isChar_zero`, `IsChar.add`, `isChar_of_mem_virtualChars`, `IsChar.comp`, `IsChar.mem_virtualChars`, `IsChar.isClassFunction`, `IsChar.exists_finMean_eq_natCast`](09-isChar_zero-and-6-more.md) | theorems | 225–265 | — | — | ⬜ | *not described yet* |
| 10 | [`sum_finMean_mul_addChar`](10-sum_finMean_mul_addChar.md) | lemma | 268–279 | — | — | ⬜ | *not described yet* |
| 11 | [`IsChar.exists_sum_addChar_zpowers`](11-IsChar.exists_sum_addChar_zpowers.md) | lemma | 282–305 | — | — | ⬜ | *not described yet* |
| 12 | [`IsChar.apply_inv`](12-IsChar.apply_inv.md) | lemma | 308–313 | — | — | ⬜ | *not described yet* |
| 13 | [`IsChar.isIntegral`](13-IsChar.isIntegral.md) | lemma | 316–326 | — | — | ⬜ | *not described yet* |
| 14 | [`IsChar.norm_apply_le`](14-IsChar.norm_apply_le.md) | lemma | 329–336 | — | — | ⬜ | *not described yet* |
| 15 | [`IsChar.star`](15-IsChar.star.md) | lemma | 339–343 | — | — | ⬜ | *not described yet* |
| 16 | [`IsChar.exists_classInner_eq`](16-IsChar.exists_classInner_eq.md) | lemma | 346–361 | — | — | ⬜ | *not described yet* |
| 17 | [`comp_mem_virtualChars`](17-comp_mem_virtualChars.md) | lemma | 364–370 | — | — | ⬜ | *not described yet* |
| 18 | [`isClassFunction_of_mem_virtualChars`](18-isClassFunction_of_mem_virtualChars.md) | lemma | 373–381 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `IsClassFunction.commute`, `asAlgebraHom_eq_sum`](19-IsClassFunction.commute-and-1-more.md) | theorems | 384–416 | — | — | ⬜ | *not described yet* |
| 20 | [`IsCentralProj`](20-IsCentralProj.md) | def | 419–421 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `IsCentralProj.isIdempotentElem`, `IsCentralProj.isClassFunction`](21-IsCentralProj.isIdempotentElem-and-1-more.md) | theorems | 424–427 | — | — | ⬜ | *not described yet* |
| 22 | [`piTensorElem`](22-piTensorElem.md) | def | 430–440 | — | — | ⬜ | *not described yet* |
| 23 | [`asAlgebraHom_piTensorElem_mulSingle`](23-asAlgebraHom_piTensorElem_mulSingle.md) | lemma | 443–463 | — | — | ⬜ | *not described yet* |
| 24 | [`piTensorElem_apply_eq_zero`](24-piTensorElem_apply_eq_zero.md) | lemma | 466–475 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `piTensorElem_mul_eq_zero`, `one_sub`, `map`](25-piTensorElem_mul_eq_zero-and-2-more.md) | theorems | 478–497 | — | — | ⬜ | *not described yet* |
| 26 | [`piTensorElem`](26-piTensorElem.md) | lemma | 500–506 | — | — | ⬜ | *not described yet* |
| 27 | [`blockRepresentation`](27-blockRepresentation.md) | def | 509–537 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_isChar_trace_block`](28-exists_isChar_trace_block.md) | lemma | 540–549 | — | — | ⬜ | *not described yet* |
| 29 | [`IsClassFunction.exists_block_eq_algebraMap`](29-IsClassFunction.exists_block_eq_algebraMap.md) | lemma | 552–560 | — | — | ⬜ | *not described yet* |
| 30 | [`IsChar.sum_conj_mul_eq_of_block`](30-IsChar.sum_conj_mul_eq_of_block.md) | lemma | 563–578 | — | — | ⬜ | *not described yet* |
| 31 | [`sum_mul_trace_block_eq_card_mul`](31-sum_mul_trace_block_eq_card_mul.md) | lemma | 581–603 | — | — | ⬜ | *not described yet* |
| 32 | [`classInner_eq_sum_of_eq_sum`](32-classInner_eq_sum_of_eq_sum.md) | lemma | 606–613 | — | — | ⬜ | *not described yet* |
| 33 | [`eq_of_eq_sum_of_classInner_eq_intCast`](33-eq_of_eq_sum_of_classInner_eq_intCast.md) | lemma | 616–641 | — | — | ⬜ | *not described yet* |
| 34 | [`IsExpansionFamily`](34-IsExpansionFamily.md) | structure | 644–655 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_isExpansionFamily`](35-exists_isExpansionFamily.md) | lemma | 658–682 | — | — | ⬜ | *not described yet* |
| 36 | [`IsClassFunction.isIrreducibleChar_of_classInner_eq_intCast`](36-IsClassFunction.isIrreducibleChar_of_classInner_eq_intCast.md) | lemma | 685–706 | — | — | ⬜ | *not described yet* |
| 37 | [`IsClassFunction.mem_virtualChars`](37-IsClassFunction.mem_virtualChars.md) | lemma | 709–720 | — | — | ⬜ | *not described yet* |
| 38 | [`IsClassFunction.exists_eq_mul_groupAlgElem_mul`](38-IsClassFunction.exists_eq_mul_groupAlgElem_mul.md) | lemma | 723–740 | — | — | ⬜ | *not described yet* |
| 39 | [`isIrreducibleChar_and_mem_virtualChars_and_exists_mul`](39-isIrreducibleChar_and_mem_virtualChars_and_exists_mul.md) | lemma | 743–760 | — | — | ⬜ | *not described yet* |
| 40 | [`IsChar.asAlgebraHom_groupAlgElem_eq_zero`](40-IsChar.asAlgebraHom_groupAlgElem_eq_zero.md) | lemma | 763–786 | — | — | ⬜ | *not described yet* |
| 41 | [`IsChar.asAlgebraHom_groupAlgElem_eq_zero_iff`](41-IsChar.asAlgebraHom_groupAlgElem_eq_zero_iff.md) | lemma | 789–804 | — | — | ⬜ | *not described yet* |
| 42 | [`New.IsCentralProj.isChar_card_mul_coeff`](42-New.IsCentralProj.isChar_card_mul_coeff.md) | lemma | 807–839 | — | — | ⬜ | *not described yet* |
| 43 | [`New.IsCentralProj.exists_character_eq_and_finrank_le_card`](43-New.IsCentralProj.exists_character_eq_and_finrank_le_card.md) | lemma | 842–860 | — | — | ⬜ | *not described yet* |
| 44 | [`New.IsCentralProj.norm_coeff_le_one`](44-New.IsCentralProj.norm_coeff_le_one.md) | lemma | 863–871 | — | — | ⬜ | *not described yet* |
| 45 | [`self_adjoint`](45-self_adjoint.md) | lemma | 874–902 | — | — | ⬜ | *not described yet* |
| 46 | [`sum_norm_sq_conv_le`](46-sum_norm_sq_conv_le.md) | lemma | 905–939 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/Defs.lean`](../../../Adelic/Unitary/Defs.lean/README.md)

**Used by files:** [`src/Lib/LocalGL/Green/HallAlgebra.lean`](../../../LocalGL/Green/HallAlgebra.lean/README.md)
<!-- /frag:index -->
