<!-- frag:readme file src/Lib/GaloisRep/BaseChange/IwahoriEigenforms.lean -->
# `src/Lib/GaloisRep/BaseChange/IwahoriEigenforms.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 877 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [IwahoriEigenforms.lean](../../../../../../src/Lib/GaloisRep/BaseChange/IwahoriEigenforms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `map_mem_proIwahori_iff_of_isometry`, `v_ringHom_pow_apply`](02-map_mem_proIwahori_iff_of_isometry-and-1-more.md) | theorems | 65–78 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_coboundary_proIwahori`](03-exists_coboundary_proIwahori.md) | lemma | 81–130 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_twisted_conj_diag_and_twistedNorm_conj`](04-exists_twisted_conj_diag_and_twistedNorm_conj.md) | lemma | 133–158 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_conj_map_eq_twistedNorm_diagGL`](05-exists_conj_map_eq_twistedNorm_diagGL.md) | lemma | 161–188 | — | — | ⬜ | *not described yet* |
| 6 | [`eq_of_prod_ringHom_pow_apply_eq`](06-eq_of_prod_ringHom_pow_apply_eq.md) | lemma | 191–204 | — | — | ⬜ | *not described yet* |
| 7 | [`charpoly_diagonal_dvd_twistedNorm_sub_X`](07-charpoly_diagonal_dvd_twistedNorm_sub_X.md) | lemma | 207–226 | — | — | ⬜ | *not described yet* |
| 8 | [`aeval_eq_conj_diagonal_eval`](08-aeval_eq_conj_diagonal_eval.md) | lemma | 229–254 | — | — | ⬜ | *not described yet* |
| 9 | [`mem_iwahoriDoubleCoset_of_conj_map_eq_twistedNorm`](09-mem_iwahoriDoubleCoset_of_conj_map_eq_twistedNorm.md) | lemma | 257–310 | — | — | ⬜ | *not described yet* |
| 10 | [`inv_mul_mem_proIwahori_of_twisted_conj`](10-inv_mul_mem_proIwahori_of_twisted_conj.md) | lemma | 313–327 | — | — | ⬜ | *not described yet* |
| 11 | [`IsIwahoriMatchingPolynomial`](11-IsIwahoriMatchingPolynomial.md) | structure | 330–348 | — | — | ⬜ | *not described yet* |
| 12 | [`proIwahori_doubleCoset_match`](12-proIwahori_doubleCoset_match.md) | lemma | 351–432 | — | — | ⬜ | *not described yet* |
| 13 | [`iterate_adeleMap_apply`](13-iterate_adeleMap_apply.md) | lemma | 435–462 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_local_norm_eq`](14-exists_local_norm_eq.md) | lemma | 465–504 | — | — | ⬜ | *not described yet* |
| 15 | [`locMap_pow_finrank_eq_one`](15-locMap_pow_finrank_eq_one.md) | lemma | 507–515 | — | — | ⬜ | *not described yet* |
| 16 | [`mem_range_locMap_of_locMap_eq_self`](16-mem_range_locMap_of_locMap_eq_self.md) | lemma | 518–540 | — | — | ⬜ | *not described yet* |
| 17 | [`locMap_localNorm_eq_prod`](17-locMap_localNorm_eq_prod.md) | lemma | 543–558 | — | — | ⬜ | *not described yet* |
| 18 | [`cocyclesSplit_comap_proIwahori`](18-cocyclesSplit_comap_proIwahori.md) | lemma | 561–599 | — | — | ⬜ | *not described yet* |
| 19 | [`map_evalAt_twistedNorm_one_add_idem_smul`](19-map_evalAt_twistedNorm_one_add_idem_smul.md) | lemma | 602–614 | — | — | ⬜ | *not described yet* |
| 20 | [`isMatchingPairAbove_proIwahori`](20-isMatchingPairAbove_proIwahori.md) | lemma | 617–700 | — | — | ⬜ | *not described yet* |
| 21 | [`isLocalMatching_proIwahori`](21-isLocalMatching_proIwahori.md) | lemma | 703–768 | — | — | ⬜ | *not described yet* |
| 22 | [`heckeFun_iwahoriDoubleCoset_mul`](22-heckeFun_iwahoriDoubleCoset_mul.md) | lemma | 771–787 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_baseChange_isIwahoriEigen`](23-exists_baseChange_isIwahoriEigen.md) | lemma | 790–877 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/BaseChange/PrimeDegreeTransfer.lean`](../PrimeDegreeTransfer.lean/README.md) · [`src/Lib/GaloisRep/LocalGlobal/LocalFormTypes.lean`](../../LocalGlobal/LocalFormTypes.lean/README.md) · [`src/Lib/LocalGL/Iwahori/HeckeDegrees.lean`](../../../LocalGL/Iwahori/HeckeDegrees.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/LocalGlobal/IwahoriCompatibility.lean`](../../LocalGlobal/IwahoriCompatibility.lean/README.md)
<!-- /frag:index -->
