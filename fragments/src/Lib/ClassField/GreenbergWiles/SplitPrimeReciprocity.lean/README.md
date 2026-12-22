<!-- frag:readme file src/Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean -->
# `src/Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 988 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [SplitPrimeReciprocity.lean](../../../../../../src/Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`trivialisedCocycles`](02-trivialisedCocycles.md) | def | 58–68 | — | — | ⬜ | *not described yet* |
| 3 | [`mem_trivialisedCocycles`](03-mem_trivialisedCocycles.md) | lemma | 71–76 | — | — | ⬜ | *not described yet* |
| 4 | [`HasFewCocycles`](04-HasFewCocycles.md) | abbrev | 79–81 | — | — | ⬜ | *not described yet* |
| 5 | [`map`](05-map.md) | def | 84–96 | — | — | ⬜ | *not described yet* |
| 6 | [`card_eq_of_isShortExact`](06-card_eq_of_isShortExact.md) | lemma | 99–132 | — | — | ⬜ | *not described yet* |
| 7 | [`snd_mem_Z1`](07-snd_mem_Z1.md) | lemma | 135–152 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_mem_of_orbit_reps`](08-exists_mem_of_orbit_reps.md) | lemma | 155–191 | — | — | ⬜ | *not described yet* |
| 9 | [`out_inv_mul_mul_out_mem`](09-out_inv_mul_mul_out_mem.md) | lemma | 194–201 | — | — | ⬜ | *not described yet* |
| 10 | [`corestrict_mem`](10-corestrict_mem.md) | lemma | 204–251 | — | — | ⬜ | *not described yet* |
| 11 | [`hasFewCocycles_of_isShortExact`](11-hasFewCocycles_of_isShortExact.md) | lemma | 254–282 | — | — | ⬜ | *not described yet* |
| 12 | [`eq_one_or_isComplexConj`](12-eq_one_or_isComplexConj.md) | lemma | 285–328 | — | — | ⬜ | *not described yet* |
| 13 | [`IsTameGeneratorFor.exists_apply_eq_nsmul`](13-IsTameGeneratorFor.exists_apply_eq_nsmul.md) | lemma | 331–355 | — | — | ⬜ | *not described yet* |
| 14 | [`IsLargeLevel.SplitPlaces.apply_inertia_eq_zero`](14-IsLargeLevel.SplitPlaces.apply_inertia_eq_zero.md) | lemma | 358–387 | — | — | ⬜ | *not described yet* |
| 15 | [`kummer_eq_zero_of_mem_inertiaGroup`](15-kummer_eq_zero_of_mem_inertiaGroup.md) | lemma | 390–406 | — | — | ⬜ | *not described yet* |
| 16 | [`IsTameGeneratorFor.kummer_apply_conj`](16-IsTameGeneratorFor.kummer_apply_conj.md) | lemma | 409–453 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_kummer_root`](17-exists_kummer_root.md) | lemma | 456–471 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `IsKummerMap`, `liftToFixedField`](18-IsKummerMap-and-1-more.md) | definitions | 474–489 | — | — | ⬜ | *not described yet* |
| 19 | [`kummer_conj_liftToFixedField`](19-kummer_conj_liftToFixedField.md) | lemma | 492–510 | — | — | ⬜ | *not described yet* |
| 20 | [`IsLargeLevel.SplitPlaces.kummer_frob_liftToFixedField`](20-IsLargeLevel.SplitPlaces.kummer_frob_liftToFixedField.md) | lemma | 513–532 | — | — | ⬜ | *not described yet* |
| 21 | [`snd_trivialisedCocycles_eq_zero_of_smul_eq`](21-snd_trivialisedCocycles_eq_zero_of_smul_eq.md) | lemma | 535–543 | — | — | ⬜ | *not described yet* |
| 22 | [`snd_trivialisedCocycles_eq_zero_of_isComplexConj`](22-snd_trivialisedCocycles_eq_zero_of_isComplexConj.md) | lemma | 546–558 | — | — | ⬜ | *not described yet* |
| 23 | [`snd_eq_zero_of_mem_decompGroup`](23-snd_eq_zero_of_mem_decompGroup.md) | lemma | 561–571 | — | — | ⬜ | *not described yet* |
| 24 | [`IsLargeLevel.SplitPlaces.snd_eq_zero_of_snd_generators_eq_zero`](24-IsLargeLevel.SplitPlaces.snd_eq_zero_of_snd_generators_eq_ze.md) | lemma | 574–601 | — | — | ⬜ | *not described yet* |
| 25 | [`IsLargeLevel.SplitPlaces.sum_ord_smul_kummer_frob_eq_zero`](25-IsLargeLevel.SplitPlaces.sum_ord_smul_kummer_frob_eq_zero.md) | lemma | 604–654 | — | — | ⬜ | *not described yet* |
| 26 | [`IsLargeLevel.SplitPlaces.sum_symbol_smul_snd_generators_eq_zero`](26-IsLargeLevel.SplitPlaces.sum_symbol_smul_snd_generators_eq_z.md) | lemma | 657–723 | — | — | ⬜ | *not described yet* |
| 27 | [`IsLargeLevel.SplitPlaces.exists_mem_trivialisedCocycles_of_valuation`](27-IsLargeLevel.SplitPlaces.exists_mem_trivialisedCocycles_of_v.md) | lemma | 726–809 | — | — | ⬜ | *not described yet* |
| 28 | [`IsLargeLevel.SplitPlaces.exists_mem_trivialisedCocycles_of_sum_symbol_mul_eq_zero`](28-IsLargeLevel.SplitPlaces.exists_mem_trivialisedCocycles_of_s.md) | lemma | 812–880 | — | — | ⬜ | *not described yet* |
| 29 | [`IsLargeLevel.SplitPlaces.PowerResidueSymbols`](29-IsLargeLevel.SplitPlaces.PowerResidueSymbols.md) | structure | 883–909 | — | — | ⬜ | *not described yet* |
| 30 | [`IsLargeLevel.SplitPlaces.exists_powerResidueSymbols`](30-IsLargeLevel.SplitPlaces.exists_powerResidueSymbols.md) | theorem | 912–951 | — | — | ⬜ | *not described yet* |
| 31 | [`IsLargeLevel.SplitPlaces.power_residue_reciprocity`](31-IsLargeLevel.SplitPlaces.power_residue_reciprocity.md) | lemma | 954–988 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GreenbergWiles/SelmerLevels.lean`](../SelmerLevels.lean/README.md)

**Used by files:** [`src/Lib/ClassField/GreenbergWiles/CocycleCounts.lean`](../CocycleCounts.lean/README.md) · [`src/Lib/ClassField/GreenbergWiles/SelmerRelations.lean`](../SelmerRelations.lean/README.md)
<!-- /frag:index -->
