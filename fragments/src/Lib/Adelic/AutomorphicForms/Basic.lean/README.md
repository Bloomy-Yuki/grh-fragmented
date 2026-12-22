<!-- frag:readme file src/Lib/Adelic/AutomorphicForms/Basic.lean -->
# `src/Lib/Adelic/AutomorphicForms/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 517 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [Basic.lean](../../../../../../src/Lib/Adelic/AutomorphicForms/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `typeKernel`, `realConv`, `finRightRep`](02-typeKernel-and-2-more.md) | definitions | 68–84 | — | — | ⬜ | *not described yet* |
| 3 | [`ThetaKernel`](03-ThetaKernel.md) | structure | 87–102 | — | — | ⬜ | *not described yet* |
| 4 | [`IsAutomorphic`](04-IsAutomorphic.md) | structure | 105–118 | — | — | ⬜ | *not described yet* |
| 5 | [`isAutomorphic_const`](05-isAutomorphic_const.md) | lemma | 121–124 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `petersson`, `IsForm`](06-petersson-and-1-more.md) | definitions | 127–140 | — | — | ⬜ | *not described yet* |
| 7 | [`IsAutomorphic.map₂`](07-IsAutomorphic.map2.md) | lemma | 143–158 | — | — | ⬜ | *not described yet* |
| 8 | [`IsAutomorphic.conj`](08-IsAutomorphic.conj.md) | lemma | 161–162 | — | — | ⬜ | *not described yet* |
| 9 | [`IsAutomorphic.comp_mul_right`](09-IsAutomorphic.comp_mul_right.md) | lemma | 165–177 | — | — | ⬜ | *not described yet* |
| 10 | [`IsAutomorphic.eq_zero_of_petersson_self`](10-IsAutomorphic.eq_zero_of_petersson_self.md) | lemma | 180–195 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `IsForm.isBoundedMeasurable`, `IsForm.memLp`](11-IsForm.isBoundedMeasurable-and-1-more.md) | theorems | 198–203 | — | — | ⬜ | *not described yet* |
| 12 | [`IsForm.comp_mul_right`](12-IsForm.comp_mul_right.md) | lemma | 206–214 | — | — | ⬜ | *not described yet* |
| 13 | [`isForm_zero`](13-isForm_zero.md) | lemma | 217–222 | — | — | ⬜ | *not described yet* |
| 14 | [`IsForm.smul_add_smul`](14-IsForm.smul_add_smul.md) | lemma | 225–245 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `formSubmodule`, `Form`, `instance : CoeFun (V.Form e) fun _ : V.Form e ↦ G E s → ℂ`](15-formSubmodule-and-2-more.md) | definitions | 248–262 | — | — | ⬜ | *not described yet* |
| 16 | [`Form.isForm`](16-Form.isForm.md) | lemma | 265–266 | — | — | ⬜ | *not described yet* |
| 17 | [`Form.toL2`](17-Form.toL2.md) | def | 269–274 | — | — | ⬜ | *not described yet* |
| 18 | [`Form.petersson_eq_inner_toL2`](18-Form.petersson_eq_inner_toL2.md) | lemma | 277–287 | — | — | ⬜ | *not described yet* |
| 19 | [`peterssonCore`](19-peterssonCore.md) | instance | 290–299 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `instance : NormedAddCommGroup (V.Form e)`, `instance : InnerProductSpace ℂ (V.Form e)`](20-instance-NormedAddCommGroup-V.Form-e-and-1-more.md) | definitions | 302–305 | — | — | ⬜ | *not described yet* |
| 21 | [`formRep`](21-formRep.md) | def | 308–317 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `one_le_height`, `height_pos`](22-one_le_height-and-1-more.md) | theorems | 320–344 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_height_le_mul`](23-exists_height_le_mul.md) | theorem | 347–378 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_mul_height_pow_le`](24-exists_mul_height_pow_le.md) | theorem | 381–391 | — | — | ⬜ | *not described yet* |
| 25 | [`IsRapid.bounded`](25-IsRapid.bounded.md) | theorem | 394–397 | — | — | ⬜ | *not described yet* |
| 26 | [`IsRapid.mul`](26-IsRapid.mul.md) | lemma | 400–413 | — | — | ⬜ | *not described yet* |
| 27 | [`IsRapid.comp_mul_right`](27-IsRapid.comp_mul_right.md) | theorem | 416–431 | — | — | ⬜ | *not described yet* |
| 28 | [`IsRapid.integrable`](28-IsRapid.integrable.md) | theorem | 434–438 | — | — | ⬜ | *not described yet* |
| 29 | [`IsRapid.smul_add_smul`](29-IsRapid.smul_add_smul.md) | theorem | 441–455 | — | — | ⬜ | *not described yet* |
| 30 | [`rapidFunctions`](30-rapidFunctions.md) | def | 458–467 | — | — | ⬜ | *not described yet* |
| 31 | [`star_mem_rapidFunctions`](31-star_mem_rapidFunctions.md) | theorem | 470–477 | — | — | ⬜ | *not described yet* |
| 32 | [`isRapid_of_isCocompact`](32-isRapid_of_isCocompact.md) | lemma | 480–505 | — | — | ⬜ | *not described yet* |
| 33 | [`IsAutomorphic.mem_rapidFunctions`](33-IsAutomorphic.mem_rapidFunctions.md) | lemma | 508–517 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Reduction/DefiniteClassSums.lean`](../../Reduction/DefiniteClassSums.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/RealConvolution.lean`](../RealConvolution.lean/README.md) · [`src/Lib/Weil/DualPair/WeilAction.lean`](../../../Weil/DualPair/WeilAction.lean/README.md)
<!-- /frag:index -->
