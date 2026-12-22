<!-- frag:readme file src/Lib/LocalGL/Shintani/CosetDescent.lean -->
# `src/Lib/LocalGL/Shintani/CosetDescent.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 885 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [CosetDescent.lean](../../../../../../src/Lib/LocalGL/Shintani/CosetDescent.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `galActionGL`, `GalSemidirect`, `HasFixedField`, `DescendsTo`, `HasCommonLift`, `Lift`](02-galActionGL-and-5-more.md) | definitions | 72–109 | — | — | ⬜ | *not described yet* |
| 3 | [`reindexGL_comp_galActionGL`](03-reindexGL_comp_galActionGL.md) | lemma | 112–126 | — | — | ⬜ | *not described yet* |
| 4 | [`descendsTo_comp_reindexGL`](04-descendsTo_comp_reindexGL.md) | lemma | 129–149 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `Lift.hasCommonLift`, `isClassFunction_evalGL`, `evalGL_sub`, `evalGL_mulMoebius`, `DescendsTo.of_evalGL_eq`](05-Lift.hasCommonLift-and-4-more.md) | theorems | 152–186 | — | — | ⬜ | *not described yet* |
| 6 | [`evalGL_moebius_add_one_sub_constOne_pow_mul`](06-evalGL_moebius_add_one_sub_constOne_pow_mul.md) | lemma | 189–197 | — | — | ⬜ | *not described yet* |
| 7 | [`moebius_add_one_sub_constOne_pow_succ_mul`](07-moebius_add_one_sub_constOne_pow_succ_mul.md) | lemma | 200–206 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_isRootChoice_GL`](08-exists_isRootChoice_GL.md) | lemma | 209–236 | — | — | ⬜ | *not described yet* |
| 9 | [`DescendsTo.iff_comp_inl_eq_evalGL`](09-DescendsTo.iff_comp_inl_eq_evalGL.md) | lemma | 239–258 | — | — | ⬜ | *not described yet* |
| 10 | [`Lift.exists_lift_of_descendsTo`](10-Lift.exists_lift_of_descendsTo.md) | lemma | 261–276 | — | — | ⬜ | *not described yet* |
| 11 | [`hasCommonLift_of_gal_trivial`](11-hasCommonLift_of_gal_trivial.md) | lemma | 279–295 | — | — | ⬜ | *not described yet* |
| 12 | [`Lift.rankPart_of_hasCommonLift`](12-Lift.rankPart_of_hasCommonLift.md) | lemma | 298–307 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `Lift.lift_constOne`, `Lift.one`, `Lift.evalGL_mem_virtualChars`](13-Lift.lift_constOne-and-2-more.md) | theorems | 310–331 | — | — | ⬜ | *not described yet* |
| 14 | [`Lift.sub`](14-Lift.sub.md) | lemma | 334–345 | — | — | ⬜ | *not described yet* |
| 15 | [`DescendsTo.induceClassFn_parabolic`](15-DescendsTo.induceClassFn_parabolic.md) | lemma | 348–397 | — | — | ⬜ | *not described yet* |
| 16 | [`sum_evalGL_prod_rankPart`](16-sum_evalGL_prod_rankPart.md) | lemma | 400–413 | — | — | ⬜ | *not described yet* |
| 17 | [`Lift.mul`](17-Lift.mul.md) | lemma | 416–464 | — | — | ⬜ | *not described yet* |
| 18 | [`Lift.mulMoebius`](18-Lift.mulMoebius.md) | lemma | 467–496 | — | — | ⬜ | *not described yet* |
| 19 | [`Lift.rankPart_mulMoebius_mul_constOne`](19-Lift.rankPart_mulMoebius_mul_constOne.md) | lemma | 499–512 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_norm_char_semidirect`](20-exists_norm_char_semidirect.md) | lemma | 515–562 | — | — | ⬜ | *not described yet* |
| 21 | [`simClassOf_leftMulMatrix`](21-simClassOf_leftMulMatrix.md) | lemma | 565–594 | — | — | ⬜ | *not described yet* |
| 22 | [`basis_repr_congr_one_apply`](22-basis_repr_congr_one_apply.md) | lemma | 597–606 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_range_unitsMap_includeRight_iff`](23-mem_range_unitsMap_includeRight_iff.md) | lemma | 609–630 | — | — | ⬜ | *not described yet* |
| 24 | [`descendsTo_induceClassFn_greenCuspidal_mulMoebius`](24-descendsTo_induceClassFn_greenCuspidal_mulMoebius.md) | lemma | 633–698 | — | — | ⬜ | *not described yet* |
| 25 | [`descendsTo_induceClassFn_of_rankInner_eq`](25-descendsTo_induceClassFn_of_rankInner_eq.md) | lemma | 701–757 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_torus_induced_descendsTo`](26-exists_torus_induced_descendsTo.md) | lemma | 760–816 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_lift_brauerLift`](27-exists_lift_brauerLift.md) | lemma | 819–885 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/ComponentsAndBlockSums.lean`](../../../Adelic/Unitary/ComponentsAndBlockSums.lean/README.md) · [`src/Lib/LocalGL/Green/CuspidalFunctions.lean`](../../Green/CuspidalFunctions.lean/README.md) · [`src/Lib/LocalGL/Shintani/CosetRootChoice.lean`](../CosetRootChoice.lean/README.md)

**Used by files:** [`src/Lib/LocalGL/Green/LabelCharacters.lean`](../../Green/LabelCharacters.lean/README.md)
<!-- /frag:index -->
