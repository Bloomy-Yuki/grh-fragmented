<!-- frag:readme file src/Lib/LocalGL/Green/HallAlgebra.lean -->
# `src/Lib/LocalGL/Green/HallAlgebra.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1209 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [HallAlgebra.lean](../../../../../../src/Lib/LocalGL/Green/HallAlgebra.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `SimClass`, `Hall`, `simClassOf`](02-SimClass-and-2-more.md) | definitions | 65–86 | — | — | ⬜ | *not described yet* |
| 3 | [`simClassOf_out`](03-simClassOf_out.md) | lemma | 89–90 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `StableSubspace`, `StableSubspace.endOnSub`, `StableSubspace.endOnQuot`, `SimClass.dim`](04-StableSubspace-and-3-more.md) | definitions | 93–110 | — | — | ⬜ | *not described yet* |
| 5 | [`SimClass.dim_mk`](05-SimClass.dim_mk.md) | lemma | 113–120 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `SimClass.charpoly`, `instance : Mul (Hall k)`, `Hall.constOne`, `Hall.rankPart`, `instance : One (Hall k)`, `Hall.evalGL`](06-SimClass.charpoly-and-5-more.md) | definitions | 123–159 | — | — | ⬜ | *not described yet* |
| 7 | [`simClassOf_eq_iff`](07-simClassOf_eq_iff.md) | lemma | 162–204 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `simClassOf_eq_of_equiv`, `exists_equiv_simClassOf_out`, `dim_simClassOf`, `charpoly_simClassOf`, `Hall.ext`, `Hall.mul_apply`](08-simClassOf_eq_of_equiv-and-5-more.md) | theorems | 207–249 | — | — | ⬜ | *not described yet* |
| 9 | [`Hall.mul_apply_eq_zero_of_dim_lt`](09-Hall.mul_apply_eq_zero_of_dim_lt.md) | lemma | 252–266 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `Hall.add_apply`, `Hall.zero_apply`, `Hall.neg_apply`, `Hall.smul_apply`, `Hall.one_apply`](10-Hall.add_apply-and-4-more.md) | theorems | 269–286 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `blockTriangularEnd`, `fintypeStableSubspace`, `fintypeLinearHom`](11-blockTriangularEnd-and-2-more.md) | definitions | 289–302 | — | — | ⬜ | *not described yet* |
| 12 | [`simClassOf_endOnQuot`](12-simClassOf_endOnQuot.md) | lemma | 305–315 | — | — | ⬜ | *not described yet* |
| 13 | [`simClassOf_endOnSub`](13-simClassOf_endOnSub.md) | lemma | 318–326 | — | — | ⬜ | *not described yet* |
| 14 | [`StableSubspace.comap`](14-StableSubspace.comap.md) | def | 329–333 | — | — | ⬜ | *not described yet* |
| 15 | [`simClassOf_endOnSub_comap`](15-simClassOf_endOnSub_comap.md) | lemma | 336–344 | — | — | ⬜ | *not described yet* |
| 16 | [`StableSubspace.sum_comap`](16-StableSubspace.sum_comap.md) | lemma | 347–370 | — | — | ⬜ | *not described yet* |
| 17 | [`simClassOf_endOnQuot_comap`](17-simClassOf_endOnQuot_comap.md) | lemma | 373–387 | — | — | ⬜ | *not described yet* |
| 18 | [`Hall.mul_simClassOf`](18-Hall.mul_simClassOf.md) | lemma | 390–403 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_nondegenerate_mul_form`](19-exists_nondegenerate_mul_form.md) | lemma | 406–427 | — | — | ⬜ | *not described yet* |
| 20 | [`simClassOf_eq_dualMap`](20-simClassOf_eq_dualMap.md) | lemma | 430–449 | — | — | ⬜ | *not described yet* |
| 21 | [`instance : CommRing (Hall k)`](21-instance-CommRing-Hall-k.md) | instance | 452–498 | — | — | ⬜ | *not described yet* |
| 22 | [`Hall.one_sub_constOne_pow_apply_eq_zero`](22-Hall.one_sub_constOne_pow_apply_eq_zero.md) | lemma | 501–519 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : Algebra ℂ (Hall k)`](23-instance-Algebra-C-Hall-k.md) | instance | 522–526 | — | — | ⬜ | *not described yet* |
| 24 | [`Hall.isUnit_constOne`](24-Hall.isUnit_constOne.md) | lemma | 529–553 | — | — | ⬜ | *not described yet* |
| 25 | [Short definitions: `blockAverage`, `moebius`, `mulMoebius`, `IsCuspidal`, `rankInner`, `skew`, `brauerLift`, `greenCuspidal`](25-blockAverage-and-7-more.md) | definitions | 556–618 | — | — | ⬜ | *not described yet* |
| 26 | [`blockAverage_simClassOf`](26-blockAverage_simClassOf.md) | lemma | 621–645 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_restrict_eq_and_mapQ_eq`](27-exists_restrict_eq_and_mapQ_eq.md) | lemma | 648–660 | — | — | ⬜ | *not described yet* |
| 28 | [`sum_blockAverage_mul_blockAverage_eq`](28-sum_blockAverage_mul_blockAverage_eq.md) | lemma | 663–679 | — | — | ⬜ | *not described yet* |
| 29 | [`blockAverage_mul`](29-blockAverage_mul.md) | lemma | 682–789 | — | — | ⬜ | *not described yet* |
| 30 | [`blockAverage_of_dim_eq_zero`](30-blockAverage_of_dim_eq_zero.md) | lemma | 792–805 | — | — | ⬜ | *not described yet* |
| 31 | [`charpoly_endOnSub_mul_endOnQuot`](31-charpoly_endOnSub_mul_endOnQuot.md) | lemma | 808–829 | — | — | ⬜ | *not described yet* |
| 32 | [`simClassOf_out_eq_one_iff`](32-simClassOf_out_eq_one_iff.md) | lemma | 832–854 | — | — | ⬜ | *not described yet* |
| 33 | [`rankInner_eq_classInner_simClassOf`](33-rankInner_eq_classInner_simClassOf.md) | lemma | 857–865 | — | — | ⬜ | *not described yet* |
| 34 | [`classInner_evalGL`](34-classInner_evalGL.md) | lemma | 868–874 | — | — | ⬜ | *not described yet* |
| 35 | [`rankInner_mul_eq_sum_skew`](35-rankInner_mul_eq_sum_skew.md) | lemma | 877–972 | — | — | ⬜ | *not described yet* |
| 36 | [`rankInner_mul_eq_rankInner_skew`](36-rankInner_mul_eq_rankInner_skew.md) | lemma | 975–1001 | — | — | ⬜ | *not described yet* |
| 37 | [`eq_simClassOf_zero_of_dim_eq_zero`](37-eq_simClassOf_zero_of_dim_eq_zero.md) | lemma | 1004–1010 | — | — | ⬜ | *not described yet* |
| 38 | [`mul_apply_of_dim_zero`](38-mul_apply_of_dim_zero.md) | lemma | 1013–1019 | — | — | ⬜ | *not described yet* |
| 39 | [`rankInner_mul_of_isCuspidal`](39-rankInner_mul_of_isCuspidal.md) | lemma | 1022–1047 | — | — | ⬜ | *not described yet* |
| 40 | [`skew_of_isCuspidal`](40-skew_of_isCuspidal.md) | lemma | 1050–1064 | — | — | ⬜ | *not described yet* |
| 41 | [`skew_mul`](41-skew_mul.md) | lemma | 1067–1091 | — | — | ⬜ | *not described yet* |
| 42 | [`simClassOf_submatrix`](42-simClassOf_submatrix.md) | lemma | 1094–1112 | — | — | ⬜ | *not described yet* |
| 43 | [`exists_eq_evalGL`](43-exists_eq_evalGL.md) | lemma | 1115–1124 | — | — | ⬜ | *not described yet* |
| 44 | [`classInner_evalGL_prod`](44-classInner_evalGL_prod.md) | lemma | 1127–1209 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Groups/BesselGroups.lean`](../../../General/Groups/BesselGroups.lean/README.md) · [`src/Lib/General/Groups/CharacterTheory.lean`](../../../General/Groups/CharacterTheory.lean/README.md)

**Used by files:** [`src/Lib/LocalGL/Green/CuspidalFunctions.lean`](../CuspidalFunctions.lean/README.md) · [`src/Lib/LocalGL/Shintani/CosetRootChoice.lean`](../../Shintani/CosetRootChoice.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/Edges.lean`](../../../../New/UpperBound/ElementaryDivisors/Edges.lean/README.md)
<!-- /frag:index -->
