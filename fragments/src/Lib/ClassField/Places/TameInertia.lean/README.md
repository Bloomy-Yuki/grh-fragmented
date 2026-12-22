<!-- frag:readme file src/Lib/ClassField/Places/TameInertia.lean -->
# `src/Lib/ClassField/Places/TameInertia.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 572 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [TameInertia.lean](../../../../../../src/Lib/ClassField/Places/TameInertia.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`valuation_smul_div_sub_one_lt_one`](02-valuation_smul_div_sub_one_lt_one.md) | lemma | 66–73 | — | — | ⬜ | *not described yet* |
| 3 | [`inertia_fixes_root_of_unit`](03-inertia_fixes_root_of_unit.md) | lemma | 76–86 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `ne_zero_of_tame_root`, `smul_root_eq_ratio_mul`](04-ne_zero_of_tame_root-and-1-more.md) | theorems | 89–106 | — | — | ⬜ | *not described yet* |
| 5 | [`inertia_pow_smul_div`](05-inertia_pow_smul_div.md) | lemma | 109–119 | — | — | ⬜ | *not described yet* |
| 6 | [`IsLocalGalois.exists_valuation_pow_inertia_index`](06-IsLocalGalois.exists_valuation_pow_inertia_index.md) | lemma | 122–146 | — | — | ⬜ | *not described yet* |
| 7 | [`Cohomology.exists_inertia_smul_eq_of_orbit_subset`](07-Cohomology.exists_inertia_smul_eq_of_orbit_subset.md) | lemma | 149–180 | — | — | ⬜ | *not described yet* |
| 8 | [`IsLocalGalois.exists_inertia_smul_eq_of_pow_eq`](08-IsLocalGalois.exists_inertia_smul_eq_of_pow_eq.md) | lemma | 183–201 | — | — | ⬜ | *not described yet* |
| 9 | [`IsLocalGalois.stabilizer_le_ker_of_pow_eq`](09-IsLocalGalois.stabilizer_le_ker_of_pow_eq.md) | lemma | 204–243 | — | — | ⬜ | *not described yet* |
| 10 | [`IsFrob.conj_mem_inertiaGroup`](10-IsFrob.conj_mem_inertiaGroup.md) | lemma | 246–254 | — | — | ⬜ | *not described yet* |
| 11 | [`map_eq_pow_of_smul_div_eq`](11-map_eq_pow_of_smul_div_eq.md) | lemma | 257–266 | — | — | ⬜ | *not described yet* |
| 12 | [`IsLocalGalois.stabilizer_le_ker_of_pow_eq_one`](12-IsLocalGalois.stabilizer_le_ker_of_pow_eq_one.md) | lemma | 269–306 | — | — | ⬜ | *not described yet* |
| 13 | [`IsLocalGalois.exists_map_eq_pow_of_isPrimitiveRoot`](13-IsLocalGalois.exists_map_eq_pow_of_isPrimitiveRoot.md) | lemma | 309–326 | — | — | ⬜ | *not described yet* |
| 14 | [`IsLocalGalois.map_conj_eq_pow_of_isFrob`](14-IsLocalGalois.map_conj_eq_pow_of_isFrob.md) | lemma | 329–347 | — | — | ⬜ | *not described yet* |
| 15 | [`IsLocalGalois.tame_inertia`](15-IsLocalGalois.tame_inertia.md) | lemma | 350–379 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `isUniformiser_ell`, `valuation_natCast_eq_one`, `apply_eq_pow_of_isFrob`](16-isUniformiser_ell-and-2-more.md) | theorems | 382–419 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_apply_eq_pow`](17-exists_apply_eq_pow.md) | lemma | 422–437 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_cyclotomicGp_eq_of_isClosed`](18-exists_cyclotomicGp_eq_of_isClosed.md) | lemma | 440–471 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_inertia_cyclotomicGp_eq`](19-exists_inertia_cyclotomicGp_eq.md) | lemma | 474–498 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `mul`, `pow`](20-mul-and-1-more.md) | theorems | 501–523 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_pow_of_isFrob`](21-eq_pow_of_isFrob.md) | lemma | 526–540 | — | — | ⬜ | *not described yet* |
| 22 | [`apply_eq_self_of_mem_inertiaGroup`](22-apply_eq_self_of_mem_inertiaGroup.md) | lemma | 543–563 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : NeZero (p ^ f - 1)`](23-instance-NeZero-p-f-1.md) | instance | 566–566 | — | — | ⬜ | *not described yet* |
| 24 | [`not_dvd_pow_sub_one`](24-not_dvd_pow_sub_one.md) | lemma | 569–572 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GaloisCohomology/KummerCyclicClasses.lean`](../../GaloisCohomology/KummerCyclicClasses.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/Basic.lean`](../../../PadicHodge/Crystalline/Basic.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Local/ArtinMap.lean`](../../Local/ArtinMap.lean/README.md) · [`src/Lib/PadicHodge/TateSen.lean`](../../../PadicHodge/TateSen.lean/README.md)
<!-- /frag:index -->
