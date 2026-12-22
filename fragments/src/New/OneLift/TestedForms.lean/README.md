<!-- frag:readme file src/New/OneLift/TestedForms.lean -->
# `src/New/OneLift/TestedForms.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 668 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [TestedForms.lean](../../../../../src/New/OneLift/TestedForms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [`IsPointLift`](02-IsPointLift.md) | structure | 72–90 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_isPointLift`](03-exists_isPointLift.md) | lemma | 93–120 | — | — | ⬜ | *not described yet* |
| 4 | [`classForm`](04-classForm.md) | def | 123–131 | — | — | ⬜ | *not described yet* |
| 5 | [`inner_eq_stdClassSum_gramForm`](05-inner_eq_stdClassSum_gramForm.md) | lemma | 134–140 | — | — | ⬜ | *not described yet* |
| 6 | [`inner_classForm`](06-inner_classForm.md) | lemma | 143–166 | — | — | ⬜ | *not described yet* |
| 7 | [`normalizedDescent_classForm`](07-normalizedDescent_classForm.md) | lemma | 169–191 | — | — | ⬜ | *not described yet* |
| 8 | [`pointLift`](08-pointLift.md) | def | 194–200 | — | — | ⬜ | *not described yet* |
| 9 | [`isPointLift_pointLift`](09-isPointLift_pointLift.md) | lemma | 203–207 | — | — | ⬜ | *not described yet* |
| 10 | [`pointForm`](10-pointForm.md) | def | 210–218 | — | — | ⬜ | *not described yet* |
| 11 | [`inner_pointForm`](11-inner_pointForm.md) | lemma | 221–228 | — | — | ⬜ | *not described yet* |
| 12 | [`pointFormDatum`](12-pointFormDatum.md) | def | 231–243 | — | — | ⬜ | *not described yet* |
| 13 | [`residueBlockDatum_inv_pointLift_mul`](13-residueBlockDatum_inv_pointLift_mul.md) | lemma | 246–280 | — | — | ⬜ | *not described yet* |
| 14 | [`normalizedDescent_pointForm`](14-normalizedDescent_pointForm.md) | lemma | 283–316 | — | — | ⬜ | *not described yet* |
| 15 | [`DescentPair.exists_invariant_pairing_eq_innerAt`](15-DescentPair.exists_invariant_pairing_eq_innerAt.md) | lemma | 319–354 | — | — | ⬜ | *not described yet* |
| 16 | [`LevelPlaces.LevelForm.innerAt_heckePolyOnForms`](16-LevelPlaces.LevelForm.innerAt_heckePolyOnForms.md) | lemma | 357–371 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `groupAlgAction`, `falseLiftsAt`, `IsOrthogonalToFalseLifts`, `IsTestForm`, `_root_.New.PadicPlace.ofIso`](17-groupAlgAction-and-4-more.md) | definitions | 374–427 | — | — | ⬜ | *not described yet* |
| 18 | [`_root_.New.PadicPlace.ιₚ_ofIso`](18-_root_.New.PadicPlace.-p_ofIso.md) | lemma | 430–433 | — | — | ⬜ | *not described yet* |
| 19 | [`_root_.New.Selmer.DenominatorLe`](19-_root_.New.Selmer.DenominatorLe.md) | def | 436–450 | — | — | ⬜ | *not described yet* |
| 20 | [`isOfFinOrder_prod_tamePart_det`](20-isOfFinOrder_prod_tamePart_det.md) | lemma | 453–460 | — | — | ⬜ | *not described yet* |
| 21 | [`innerAt_formAction`](21-innerAt_formAction.md) | lemma | 463–488 | — | — | ⬜ | *not described yet* |
| 22 | [`range_groupAlgAction_mem_invtSubmodule`](22-range_groupAlgAction_mem_invtSubmodule.md) | lemma | 491–505 | — | — | ⬜ | *not described yet* |
| 23 | [`heckePolyOnForms_comm`](23-heckePolyOnForms_comm.md) | lemma | 508–529 | — | — | ⬜ | *not described yet* |
| 24 | [`innerAt_groupAlgAction`](24-innerAt_groupAlgAction.md) | lemma | 532–538 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_adjoint_heckePolyOnForms_comm`](25-exists_adjoint_heckePolyOnForms_comm.md) | lemma | 541–553 | — | — | ⬜ | *not described yet* |
| 26 | [`innerAt_heckePolyOnForms_eq_zero`](26-innerAt_heckePolyOnForms_eq_zero.md) | lemma | 556–565 | — | — | ⬜ | *not described yet* |
| 27 | [`orthogonal_range_heckePolyOnForms_le_ker`](27-orthogonal_range_heckePolyOnForms_le_ker.md) | lemma | 568–576 | — | — | ⬜ | *not described yet* |
| 28 | [`normSqAt_eq_re_innerAt`](28-normSqAt_eq_re_innerAt.md) | lemma | 579–588 | — | — | ⬜ | *not described yet* |
| 29 | [`normSqAt_le_add_of_innerAt_eq_zero`](29-normSqAt_le_add_of_innerAt_eq_zero.md) | lemma | 591–599 | — | — | ⬜ | *not described yet* |
| 30 | [`mem_sup_ker_sup_range_of_isOrthogonalToFalseLifts`](30-mem_sup_ker_sup_range_of_isOrthogonalToFalseLifts.md) | lemma | 602–627 | — | — | ⬜ | *not described yet* |
| 31 | [`normSqAt_starProjection_le`](31-normSqAt_starProjection_le.md) | lemma | 630–668 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/LocalGL/Green/LabelCharacters.lean`](../../../Lib/LocalGL/Green/LabelCharacters.lean/README.md) · [`src/New/UpperBound/Objects/AuxiliaryPair.lean`](../../UpperBound/Objects/AuxiliaryPair.lean/README.md)

**Used by files:** [`src/New/Congruences/GaloisRepresentations/SelmerHypotheses.lean`](../../Congruences/GaloisRepresentations/SelmerHypotheses.lean/README.md) · [`src/New/Determinant/Twist/FitTwists.lean`](../../Determinant/Twist/FitTwists.lean/README.md) · [`src/New/OneLift/ComparisonOperator/GluedLattices.lean`](../ComparisonOperator/GluedLattices.lean/README.md)
<!-- /frag:index -->
