<!-- frag:readme file src/Lib/LocalGL/Iwahori/HeckeDegrees.lean -->
# `src/Lib/LocalGL/Iwahori/HeckeDegrees.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 701 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [HeckeDegrees.lean](../../../../../../src/Lib/LocalGL/Iwahori/HeckeDegrees.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`iwahoriDegree`](02-iwahoriDegree.md) | def | 66–70 | — | — | ⬜ | *not described yet* |
| 3 | [`mul_apply_sub_mul_apply_of_unitriangular`](03-mul_apply_sub_mul_apply_of_unitriangular.md) | lemma | 73–88 | — | — | ⬜ | *not described yet* |
| 4 | [`heckeFun_iwahoriDoubleCoset_eq_card_smul`](04-heckeFun_iwahoriDoubleCoset_eq_card_smul.md) | lemma | 91–127 | — | — | ⬜ | *not described yet* |
| 5 | [`coe_div_mem_integer_of_mem_dominantTorus`](05-coe_div_mem_integer_of_mem_dominantTorus.md) | lemma | 130–133 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `UnitriangularClasses`, `unitriangularOfClasses`](06-UnitriangularClasses-and-1-more.md) | definitions | 136–148 | — | — | ⬜ | *not described yet* |
| 7 | [`existsUnique_inv_mul_mem_proIwahori`](07-existsUnique_inv_mul_mem_proIwahori.md) | lemma | 151–206 | — | — | ⬜ | *not described yet* |
| 8 | [`heckeFun_iwahoriDoubleCoset_eq_iwahoriDegree_smul`](08-heckeFun_iwahoriDoubleCoset_eq_iwahoriDegree_smul.md) | lemma | 209–250 | — | — | ⬜ | *not described yet* |
| 9 | [`coe_normAbsChar_locField`](09-coe_normAbsChar_locField.md) | lemma | 253–255 | — | — | ⬜ | *not described yet* |
| 10 | [`heckeCoset_mulSingle_zero_eq`](10-heckeCoset_mulSingle_zero_eq.md) | lemma | 258–278 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `partialCosets`, `partialHecke`](11-partialCosets-and-1-more.md) | definitions | 281–292 | — | — | ⬜ | *not described yet* |
| 12 | [`mul_mem_partialCosets_iff`](12-mul_mem_partialCosets_iff.md) | lemma | 295–331 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `hasFiniteCosets_partialCosets`, `partialHecke_zero_eq_heckeGL`](13-hasFiniteCosets_partialCosets-and-1-more.md) | theorems | 334–345 | — | — | ⬜ | *not described yet* |
| 14 | [`partialHecke_top_eq_zero`](14-partialHecke_top_eq_zero.md) | lemma | 348–359 | — | — | ⬜ | *not described yet* |
| 15 | [`inv_mul_mem_partialCosets_iff`](15-inv_mul_mem_partialCosets_iff.md) | lemma | 362–373 | — | — | ⬜ | *not described yet* |
| 16 | [`mem_partialCosets_iff_residueKer`](16-mem_partialCosets_iff_residueKer.md) | lemma | 376–389 | — | — | ⬜ | *not described yet* |
| 17 | [`echelonRows`](17-echelonRows.md) | def | 392–395 | — | — | ⬜ | *not described yet* |
| 18 | [`mem_echelonRows`](18-mem_echelonRows.md) | lemma | 398–409 | — | — | ⬜ | *not described yet* |
| 19 | [`card_echelonRows`](19-card_echelonRows.md) | lemma | 412–416 | — | — | ⬜ | *not described yet* |
| 20 | [`card_echelonRows_mem_residueKer`](20-card_echelonRows_mem_residueKer.md) | lemma | 419–461 | — | — | ⬜ | *not described yet* |
| 21 | [`partialHecke_mem_levelSpace`](21-partialHecke_mem_levelSpace.md) | lemma | 464–469 | — | — | ⬜ | *not described yet* |
| 22 | [`partialHecke_zero_right`](22-partialHecke_zero_right.md) | lemma | 472–483 | — | — | ⬜ | *not described yet* |
| 23 | [`sum_echelonRows_indicator_partialCosets_eq`](23-sum_echelonRows_indicator_partialCosets_eq.md) | lemma | 486–522 | — | — | ⬜ | *not described yet* |
| 24 | [`partialHecke_hyperplane_count_of_invariant`](24-partialHecke_hyperplane_count_of_invariant.md) | lemma | 525–597 | — | — | ⬜ | *not described yet* |
| 25 | [`partialHecke_hyperplane_count`](25-partialHecke_hyperplane_count.md) | lemma | 600–616 | — | — | ⬜ | *not described yet* |
| 26 | [`IsExponent.apply_partialHecke`](26-IsExponent.apply_partialHecke.md) | lemma | 619–665 | — | — | ⬜ | *not described yet* |
| 27 | [`partialHecke_dual`](27-partialHecke_dual.md) | lemma | 668–701 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/LocalGL/Iwahori/QuadraticRelation.lean`](../QuadraticRelation.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeGL.lean`](../../../Weil/Unramified/HeckeGL.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/BaseChange/IwahoriEigenforms.lean`](../../../GaloisRep/BaseChange/IwahoriEigenforms.lean/README.md) · [`src/Lib/LocalGL/Iwahori/SphericalExponents.lean`](../SphericalExponents.lean/README.md) · [`src/Lib/LocalGL/SphericalChainLemma.lean`](../../SphericalChainLemma.lean/README.md)
<!-- /frag:index -->
