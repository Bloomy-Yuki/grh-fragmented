<!-- frag:readme file src/Lib/Weil/Periods/Equivariant.lean -->
# `src/Lib/Weil/Periods/Equivariant.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 469 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [Equivariant.lean](../../../../../../src/Lib/Weil/Periods/Equivariant.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | — | — | ⬜ | *not described yet* |
| 2 | [`leviPart`](02-leviPart.md) | def | 45–50 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `continuous_leviPart`, `mul_inv_inclX_leviPart_mem`, `leviPart_inclX`, `leviPart_eq_one_iff`, `leviPart_mem_Gamma`](03-continuous_leviPart-and-4-more.md) | theorems | 53–82 | — | — | ⬜ | *not described yet* |
| 4 | [`leviPart_mul_inclX`](04-leviPart_mul_inclX.md) | lemma | 85–93 | — | — | ⬜ | *not described yet* |
| 5 | [`mk_one_snd_mem_unipotent`](05-mk_one_snd_mem_unipotent.md) | lemma | 96–104 | — | — | ⬜ | *not described yet* |
| 6 | [`inclX_mk_one_snd`](06-inclX_mk_one_snd.md) | lemma | 107–115 | — | — | ⬜ | *not described yet* |
| 7 | [`leviPart_snd_eq_one`](07-leviPart_snd_eq_one.md) | lemma | 118–133 | — | — | ⬜ | *not described yet* |
| 8 | [`degreePart`](08-degreePart.md) | def | 136–144 | — | — | ⬜ | *not described yet* |
| 9 | [`degreePart_apply`](09-degreePart_apply.md) | lemma | 147–149 | — | — | ⬜ | *not described yet* |
| 10 | [`degreePart_eq_zero`](10-degreePart_eq_zero.md) | lemma | 152–158 | — | — | ⬜ | *not described yet* |
| 11 | [`degreePart_one`](11-degreePart_one.md) | lemma | 161–165 | — | — | ⬜ | *not described yet* |
| 12 | [`degreePart_two_ratCoordMatrix_mul`](12-degreePart_two_ratCoordMatrix_mul.md) | lemma | 168–185 | — | — | ⬜ | *not described yet* |
| 13 | [`shift_apply_eq_zero`](13-shift_apply_eq_zero.md) | lemma | 188–202 | — | — | ⬜ | *not described yet* |
| 14 | [`trace_shift_mul`](14-trace_shift_mul.md) | lemma | 205–215 | — | — | ⬜ | *not described yet* |
| 15 | [`commute_shift_ratCoordMatrix_inclX`](15-commute_shift_ratCoordMatrix_inclX.md) | lemma | 218–222 | — | — | ⬜ | *not described yet* |
| 16 | [`hasDegreeGe_conj`](16-hasDegreeGe_conj.md) | lemma | 225–238 | — | — | ⬜ | *not described yet* |
| 17 | [`unipotentChar`](17-unipotentChar.md) | def | 241–247 | — | — | ⬜ | *not described yet* |
| 18 | [`continuous_unipotentChar`](18-continuous_unipotentChar.md) | lemma | 250–254 | — | — | ⬜ | *not described yet* |
| 19 | [`unipotentChar_mul`](19-unipotentChar_mul.md) | lemma | 257–274 | — | — | ⬜ | *not described yet* |
| 20 | [`unipotentChar_of_mem_Gamma`](20-unipotentChar_of_mem_Gamma.md) | lemma | 277–286 | — | — | ⬜ | *not described yet* |
| 21 | [`unipotentChar_conj`](21-unipotentChar_conj.md) | lemma | 289–302 | — | — | ⬜ | *not described yet* |
| 22 | [`IsEquivariant`](22-IsEquivariant.md) | structure | 305–317 | — | — | ⬜ | *not described yet* |
| 23 | [`sourceFn`](23-sourceFn.md) | def | 320–329 | — | — | ⬜ | *not described yet* |
| 24 | [`sourceFn_mul`](24-sourceFn_mul.md) | lemma | 332–342 | — | — | ⬜ | *not described yet* |
| 25 | [`sourceFn_gramForm_mul_inclX`](25-sourceFn_gramForm_mul_inclX.md) | lemma | 345–360 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `sourceFn_inclX`, `algFormRep_apply`, `sourceFn_mul_inclX`, `sourceFn_add`, `sourceFn_smul`, `sourceFn_smul_left`](26-sourceFn_inclX-and-5-more.md) | theorems | 363–398 | — | — | ⬜ | *not described yet* |
| 27 | [`isEquivariant_sourceFn`](27-isEquivariant_sourceFn.md) | lemma | 401–438 | — | — | ⬜ | *not described yet* |
| 28 | [`IsEquivariant.eq_sourceFn`](28-IsEquivariant.eq_sourceFn.md) | lemma | 441–456 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `besselReal`, `instance : IsClosed (Y.besselReal : Set (GInf E ε))`](29-besselReal-and-1-more.md) | definitions | 459–469 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/AutomorphicAsAlgebraic.lean`](../../../Adelic/AutomorphicForms/AutomorphicAsAlgebraic.lean/README.md) · [`src/Lib/Weil/Periods/Grading.lean`](../Grading.lean/README.md)

**Used by files:** [`src/Lib/Weil/Periods/ConstantTerm.lean`](../ConstantTerm.lean/README.md) · [`src/Lib/Weil/Periods/RealAndFinitePoints.lean`](../RealAndFinitePoints.lean/README.md) · [`src/New/Spanning/Unfolding/BesselFormula.lean`](../../../../New/Spanning/Unfolding/BesselFormula.lean/README.md)
<!-- /frag:index -->
