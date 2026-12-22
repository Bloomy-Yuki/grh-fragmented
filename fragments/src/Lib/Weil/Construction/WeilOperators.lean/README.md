<!-- frag:readme file src/Lib/Weil/Construction/WeilOperators.lean -->
# `src/Lib/Weil/Construction/WeilOperators.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 946 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [WeilOperators.lean](../../../../../../src/Lib/Weil/Construction/WeilOperators.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–75 | — | — | ⬜ | *not described yet* |
| 2 | [`weilOp`](02-weilOp.md) | def | 78–84 | — | — | ⬜ | *not described yet* |
| 3 | [`integrated_moveBy_integrated`](03-integrated_moveBy_integrated.md) | lemma | 87–98 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `map_integrated_moveBy`, `modelInner_vacElem`](04-map_integrated_moveBy-and-1-more.md) | theorems | 101–117 | — | — | ⬜ | *not described yet* |
| 5 | [`integrated_moveBy_vacElem_eq_smul`](05-integrated_moveBy_vacElem_eq_smul.md) | lemma | 120–140 | — | — | ⬜ | *not described yet* |
| 6 | [`weilOp_inv_mul_weilOp_mul_weilOp`](06-weilOp_inv_mul_weilOp_mul_weilOp.md) | lemma | 143–191 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_integrated_flip_le`](07-norm_integrated_flip_le.md) | lemma | 194–201 | — | — | ⬜ | *not described yet* |
| 8 | [`weilOp_one`](08-weilOp_one.md) | lemma | 204–206 | — | — | ⬜ | *not described yet* |
| 9 | [`weilOp_mul`](09-weilOp_mul.md) | lemma | 209–220 | — | — | ⬜ | *not described yet* |
| 10 | [`modelInner_weilOp`](10-modelInner_weilOp.md) | lemma | 223–244 | — | — | ⬜ | *not described yet* |
| 11 | [`cocycleRadical`](11-cocycleRadical.md) | def | 247–259 | — | — | ⬜ | *not described yet* |
| 12 | [`weilRep`](12-weilRep.md) | def | 262–268 | — | — | ⬜ | *not described yet* |
| 13 | [`modelInner_weilRep`](13-modelInner_weilRep.md) | lemma | 271–276 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `weilRep_heisenbergOp`, `weilRep_eq_integral`, `weilRep_apply_eq_integral`](14-weilRep_heisenbergOp-and-2-more.md) | theorems | 279–303 | — | — | ⬜ | *not described yet* |
| 15 | [`weilRep_apply_of_vacuum_smul`](15-weilRep_apply_of_vacuum_smul.md) | lemma | 306–322 | — | — | ⬜ | *not described yet* |
| 16 | [`conj_delta_mul_weilRep_vacElem`](16-conj_delta_mul_weilRep_vacElem.md) | lemma | 325–350 | — | — | ⬜ | *not described yet* |
| 17 | [`norm_weilRep_le`](17-norm_weilRep_le.md) | lemma | 353–360 | — | — | ⬜ | *not described yet* |
| 18 | [`continuous_weilRep`](18-continuous_weilRep.md) | lemma | 363–385 | — | — | ⬜ | *not described yet* |
| 19 | [Commands: `attribute [irreducible] weilRep`, `namespace New.Heisenberg`, `open MeasureTheory Heisenberg.Rep IsVacuum Measure ENNReal…` …](19-commands.md) | commands | 388–418 | — | — | ⬜ | *not described yet* |
| 20 | [`OrthogonalSum`](20-OrthogonalSum.md) | structure | 421–430 | — | — | ⬜ | *not described yet* |
| 21 | [`IsVacuum.wiener_bound`](21-IsVacuum.wiener_bound.md) | lemma | 433–531 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `Rep.left`, `Rep.right`, `OrthogonalSum.tmul`](22-Rep.left-and-2-more.md) | definitions | 534–562 | — | — | ⬜ | *not described yet* |
| 23 | [`OrthogonalSum.isVacuum`](23-OrthogonalSum.isVacuum.md) | lemma | 565–593 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `OrthogonalSum.measurePreserving_equiv`, `OrthogonalSum.integral_eq_integral_prod`](24-OrthogonalSum.measurePreserving_equiv-and-1-more.md) | theorems | 596–609 | — | — | ⬜ | *not described yet* |
| 25 | [`OrthogonalSum.tmul_apply`](25-OrthogonalSum.tmul_apply.md) | lemma | 612–642 | — | — | ⬜ | *not described yet* |
| 26 | [`OrthogonalSum.modelInner_tmul`](26-OrthogonalSum.modelInner_tmul.md) | lemma | 645–667 | — | — | ⬜ | *not described yet* |
| 27 | [`OrthogonalSum.norm_tmul`](27-OrthogonalSum.norm_tmul.md) | lemma | 670–682 | — | — | ⬜ | *not described yet* |
| 28 | [`OrthogonalSum.weilRep_tmul`](28-OrthogonalSum.weilRep_tmul.md) | lemma | 685–720 | — | — | ⬜ | *not described yet* |
| 29 | [`Rep.integrated_tmul`](29-Rep.integrated_tmul.md) | lemma | 723–748 | — | — | ⬜ | *not described yet* |
| 30 | [`OrthogonalSum.tmul_vacElem`](30-OrthogonalSum.tmul_vacElem.md) | lemma | 751–757 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `OrthogonalSum.heisenbergOp_tmul`, `OrthogonalSum.heisenbergOp_equiv_vacElem`](31-OrthogonalSum.heisenbergOp_tmul-and-1-more.md) | theorems | 760–775 | — | — | ⬜ | *not described yet* |
| 32 | [`OrthogonalSum.exists_restriction`](32-OrthogonalSum.exists_restriction.md) | lemma | 778–823 | — | — | ⬜ | *not described yet* |
| 33 | [`measurePreserving_equiv`](33-measurePreserving_equiv.md) | lemma | 826–866 | — | — | ⬜ | *not described yet* |
| 34 | [`map_integral_eq_integral_comp_equiv`](34-map_integral_eq_integral_comp_equiv.md) | lemma | 869–879 | — | — | ⬜ | *not described yet* |
| 35 | [`map_vacuum_comp_equiv`](35-map_vacuum_comp_equiv.md) | lemma | 882–891 | — | — | ⬜ | *not described yet* |
| 36 | [`map_integral_and_map_vacuum`](36-map_integral_and_map_vacuum.md) | lemma | 894–902 | — | — | ⬜ | *not described yet* |
| 37 | [`transport`](37-transport.md) | def | 905–927 | — | — | ⬜ | *not described yet* |
| 38 | [`transport_apply`](38-transport_apply.md) | lemma | 930–933 | — | — | ⬜ | *not described yet* |
| 39 | [`norm_transport`](39-norm_transport.md) | lemma | 936–946 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Construction/HeisenbergModel.lean`](../HeisenbergModel.lean/README.md)

**Used by files:** [`src/Lib/Weil/Construction/FiniteCocycle.lean`](../FiniteCocycle.lean/README.md) · [`src/Lib/Weil/Fock/Basic.lean`](../../Fock/Basic.lean/README.md)
<!-- /frag:index -->
