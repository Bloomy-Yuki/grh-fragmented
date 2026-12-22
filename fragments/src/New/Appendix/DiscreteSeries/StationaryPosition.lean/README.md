<!-- frag:readme file src/New/Appendix/DiscreteSeries/StationaryPosition.lean -->
# `src/New/Appendix/DiscreteSeries/StationaryPosition.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 815 · **Fragments:** 35 · **Reviewed:** 0/35 · **Source:** [StationaryPosition.lean](../../../../../../src/New/Appendix/DiscreteSeries/StationaryPosition.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–45 | — | — | ⬜ | *not described yet* |
| 2 | [`AreOppositeNodes`](02-AreOppositeNodes.md) | structure | 48–56 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `polyVec`, `isometryScale`, `alternatingSignForm`](03-polyVec-and-2-more.md) | definitions | 59–74 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `mul_polyVec`, `pow_mul_polyVec`, `eval_nodal_eq_mul_erase`, `mul_polyVec_erase`, `neg_one_pow_mul_eval_nodal_pos`, `eval_nodal_ne_zero`, `eval_nodal_pos`, `polyVec_nodal_ne_zero`](04-mul_polyVec-and-7-more.md) | theorems | 77–130 | — | — | ⬜ | *not described yet* |
| 5 | [`alternatingSignForm_polyVec`](05-alternatingSignForm_polyVec.md) | lemma | 133–161 | — | — | ⬜ | *not described yet* |
| 6 | [`alternatingSignForm_polyVec_X_pow_mul`](06-alternatingSignForm_polyVec_X_pow_mul.md) | lemma | 164–177 | — | — | ⬜ | *not described yet* |
| 7 | [`alternatingSignForm_polyVec_X_pow_mul_X_pow_mul`](07-alternatingSignForm_polyVec_X_pow_mul_X_pow_mul.md) | lemma | 180–200 | — | — | ⬜ | *not described yet* |
| 8 | [`alternatingSignForm_polyVec_erase_X_pow_mul`](08-alternatingSignForm_polyVec_erase_X_pow_mul.md) | lemma | 203–225 | — | — | ⬜ | *not described yet* |
| 9 | [`alternatingSignForm_polyVec_nodal_erase`](09-alternatingSignForm_polyVec_nodal_erase.md) | lemma | 228–256 | — | — | ⬜ | *not described yet* |
| 10 | [`isometryScale_mul_alternatingSignForm`](10-isometryScale_mul_alternatingSignForm.md) | lemma | 259–292 | — | — | ⬜ | *not described yet* |
| 11 | [`AreSeparatedNodes`](11-AreSeparatedNodes.md) | structure | 295–309 | — | — | ⬜ | *not described yet* |
| 12 | [`one_le_abs_derivative_nodal`](12-one_le_abs_derivative_nodal.md) | lemma | 312–317 | — | — | ⬜ | *not described yet* |
| 13 | [`abs_eval_nodal_le`](13-abs_eval_nodal_le.md) | lemma | 320–328 | — | — | ⬜ | *not described yet* |
| 14 | [`polyVec_sq_le`](14-polyVec_sq_le.md) | lemma | 331–353 | — | — | ⬜ | *not described yet* |
| 15 | [`abs_polyVec_le`](15-abs_polyVec_le.md) | lemma | 356–376 | — | — | ⬜ | *not described yet* |
| 16 | [`abs_isometryScale_mul_le`](16-abs_isometryScale_mul_le.md) | lemma | 379–413 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `positionVec`, `positionIsometry`](17-positionVec-and-1-more.md) | definitions | 416–440 | — | — | ⬜ | *not described yet* |
| 18 | [`positionVec_apply_inl`](18-positionVec_apply_inl.md) | lemma | 443–446 | — | — | ⬜ | *not described yet* |
| 19 | [`positionVec_apply_inr`](19-positionVec_apply_inr.md) | lemma | 449–455 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `positionIsometry_apply_inl`, `positionIsometry_apply_inl_inr`](20-positionIsometry_apply_inl-and-1-more.md) | theorems | 458–470 | — | — | ⬜ | *not described yet* |
| 21 | [`positionIsometry_apply_inr_inr`](21-positionIsometry_apply_inr_inr.md) | lemma | 473–480 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `alternatingSignForm_const_mul_left`, `alternatingSignForm_const_mul_right`](22-alternatingSignForm_const_mul_left-and-1-more.md) | theorems | 483–490 | — | — | ⬜ | *not described yet* |
| 23 | [`AreSeparatedNodes.norm_positionVec_le`](23-AreSeparatedNodes.norm_positionVec_le.md) | lemma | 493–501 | — | — | ⬜ | *not described yet* |
| 24 | [`AreSeparatedNodes.norm_positionIsometry_le`](24-AreSeparatedNodes.norm_positionIsometry_le.md) | lemma | 504–519 | — | — | ⬜ | *not described yet* |
| 25 | [`IsSteep.conjTranspose_mul_signMatrix_mul_apply`](25-IsSteep.conjTranspose_mul_signMatrix_mul_apply.md) | lemma | 522–531 | — | — | ⬜ | *not described yet* |
| 26 | [`IsSteep.conjTranspose_mul_signMatrix_mul_apply_of_real`](26-IsSteep.conjTranspose_mul_signMatrix_mul_apply_of_real.md) | lemma | 534–546 | — | — | ⬜ | *not described yet* |
| 27 | [`AreOppositeNodes.linearIndependent_positionVec`](27-AreOppositeNodes.linearIndependent_positionVec.md) | lemma | 549–565 | — | — | ⬜ | *not described yet* |
| 28 | [`IsSteep.gram_positionVec`](28-IsSteep.gram_positionVec.md) | lemma | 568–583 | — | — | ⬜ | *not described yet* |
| 29 | [`IsSteep.gram_positionIsometry_inr`](29-IsSteep.gram_positionIsometry_inr.md) | lemma | 586–604 | — | — | ⬜ | *not described yet* |
| 30 | [`IsSteep.isPosition`](30-IsSteep.isPosition.md) | lemma | 607–659 | — | — | ⬜ | *not described yet* |
| 31 | [`intDiagonal_mul_positionVec`](31-intDiagonal_mul_positionVec.md) | lemma | 662–674 | — | — | ⬜ | *not described yet* |
| 32 | [`AreSeparatedNodes.norm_pow_mulVec_positionVec_le`](32-AreSeparatedNodes.norm_pow_mulVec_positionVec_le.md) | lemma | 677–695 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_intDiagonal_mul_positionIsometry`](33-exists_intDiagonal_mul_positionIsometry.md) | lemma | 698–737 | — | — | ⬜ | *not described yet* |
| 34 | [`IsPosition.formAdjoint_mul_mul_eq`](34-IsPosition.formAdjoint_mul_mul_eq.md) | lemma | 740–751 | — | — | ⬜ | *not described yet* |
| 35 | [`IsSteep.exists_isStationary`](35-IsSteep.exists_isStationary.md) | theorem | 754–815 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/ResidueSums.lean`](../../../../Lib/General/Algebra/ResidueSums.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../../../Lib/Shimura/Uniformisation/HolomorphicFamilies.lean/README.md) · [`src/New/Appendix/DiscreteSeries/Positions.lean`](../Positions.lean/README.md)

**Used by files:** [`src/New/Appendix/DiscreteSeries/PositionGroup.lean`](../PositionGroup.lean/README.md)
<!-- /frag:index -->
