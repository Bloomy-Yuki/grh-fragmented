<!-- frag:readme file src/Lib/Adelic/AutomorphicForms/RealConvolution.lean -->
# `src/Lib/Adelic/AutomorphicForms/RealConvolution.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 659 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [RealConvolution.lean](../../../../../../src/Lib/Adelic/AutomorphicForms/RealConvolution.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`bumpProduct`](02-bumpProduct.md) | def | 66–73 | — | — | ⬜ | *not described yet* |
| 3 | [`le_prod_opNorm`](03-le_prod_opNorm.md) | theorem | 76–85 | — | — | ⬜ | *not described yet* |
| 4 | [`IsCuspKernel`](04-IsCuspKernel.md) | structure | 88–101 | — | — | ⬜ | *not described yet* |
| 5 | [`IsCuspKernel.star`](05-IsCuspKernel.star.md) | theorem | 104–118 | — | — | ⬜ | *not described yet* |
| 6 | [`isIdempotentKernel_typeKernel`](06-isIdempotentKernel_typeKernel.md) | theorem | 121–139 | — | — | ⬜ | *not described yet* |
| 7 | [`isCuspKernel_typeKernel`](07-isCuspKernel_typeKernel.md) | theorem | 142–188 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `Space.formRep_apply`, `Space.mem_levelSpace_formRep_iff`, `hasLevel_realConv`](08-Space.formRep_apply-and-2-more.md) | theorems | 191–213 | — | — | ⬜ | *not described yet* |
| 9 | [`norm_realConv_mul_sub_le`](09-norm_realConv_mul_sub_le.md) | lemma | 216–245 | — | — | ⬜ | *not described yet* |
| 10 | [`tendsto_integral_norm_translate_sub`](10-tendsto_integral_norm_translate_sub.md) | lemma | 248–262 | — | — | ⬜ | *not described yet* |
| 11 | [`eventually_norm_realConv_sub_le`](11-eventually_norm_realConv_sub_le.md) | lemma | 265–289 | — | — | ⬜ | *not described yet* |
| 12 | [`integral_mul_realConv`](12-integral_mul_realConv.md) | lemma | 292–302 | — | — | ⬜ | *not described yet* |
| 13 | [`realConv_realConv`](13-realConv_realConv.md) | theorem | 305–320 | — | — | ⬜ | *not described yet* |
| 14 | [`IsCuspKernel.exists_realConv_realConv_eq`](14-IsCuspKernel.exists_realConv_realConv_eq.md) | theorem | 323–333 | — | — | ⬜ | *not described yet* |
| 15 | [`IsIdempotentKernel.realConv_translate_realConv`](15-IsIdempotentKernel.realConv_translate_realConv.md) | theorem | 336–352 | — | — | ⬜ | *not described yet* |
| 16 | [`Space.petersson_realConv_right`](16-Space.petersson_realConv_right.md) | theorem | 355–362 | — | — | ⬜ | *not described yet* |
| 17 | [`continuous_realConv`](17-continuous_realConv.md) | theorem | 365–379 | — | — | ⬜ | *not described yet* |
| 18 | [`Space.isAutomorphic_realConv`](18-Space.isAutomorphic_realConv.md) | theorem | 382–396 | — | — | ⬜ | *not described yet* |
| 19 | [`Space.exists_form_eq_realConv`](19-Space.exists_form_eq_realConv.md) | theorem | 399–419 | — | — | ⬜ | *not described yet* |
| 20 | [`integral_comp_mul_right`](20-integral_comp_mul_right.md) | lemma | 422–453 | — | — | ⬜ | *not described yet* |
| 21 | [`inner_eq_petersson`](21-inner_eq_petersson.md) | theorem | 456–456 | — | — | ⬜ | *not described yet* |
| 22 | [`IsAutomorphic.petersson_comp_mul_right`](22-IsAutomorphic.petersson_comp_mul_right.md) | lemma | 459–469 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `inner_formRep`, `conj_petersson`](23-inner_formRep-and-1-more.md) | theorems | 472–483 | — | — | ⬜ | *not described yet* |
| 24 | [`petersson_realConv_comm`](24-petersson_realConv_comm.md) | theorem | 486–507 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `IsForm.petersson_realConv`, `IsForm.conj`](25-IsForm.petersson_realConv-and-1-more.md) | theorems | 510–528 | — | — | ⬜ | *not described yet* |
| 26 | [`IsForm.realConv_translate`](26-IsForm.realConv_translate.md) | theorem | 531–543 | — | — | ⬜ | *not described yet* |
| 27 | [`IsForm.petersson_real_translate`](27-IsForm.petersson_real_translate.md) | theorem | 546–560 | — | — | ⬜ | *not described yet* |
| 28 | [`IsForm.petersson_realConv_realConv`](28-IsForm.petersson_realConv_realConv.md) | theorem | 563–598 | — | — | ⬜ | *not described yet* |
| 29 | [`New.Space.exists_form_eq_tsum_of_fixesLeft`](29-New.Space.exists_form_eq_tsum_of_fixesLeft.md) | theorem | 601–639 | — | — | ⬜ | *not described yet* |
| 30 | [`New.Space.exists_form_eq_tsum`](30-New.Space.exists_form_eq_tsum.md) | theorem | 642–659 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/Basic.lean`](../Basic.lean/README.md) · [`src/Lib/Adelic/QuotientMeasure/IwasawaUnfolding.lean`](../../QuotientMeasure/IwasawaUnfolding.lean/README.md) · [`src/Lib/DiscreteSeries/Rigidity/KernelFixes.lean`](../../../DiscreteSeries/Rigidity/KernelFixes.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/AutomorphicAsAlgebraic.lean`](../AutomorphicAsAlgebraic.lean/README.md) · [`src/Lib/Adelic/AutomorphicForms/UnipotentRadical.lean`](../UnipotentRadical.lean/README.md) · [`src/Lib/Adelic/TraceFormula/KernelBound.lean`](../../TraceFormula/KernelBound.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaLiftConvergence.lean`](../../../Weil/DualPair/ThetaLiftConvergence.lean/README.md)
<!-- /frag:index -->
