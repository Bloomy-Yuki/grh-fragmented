<!-- frag:readme file src/Lib/PadicHodge/Kisin/Bicommutant.lean -->
# `src/Lib/PadicHodge/Kisin/Bicommutant.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 631 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [Bicommutant.lean](../../../../../../src/Lib/PadicHodge/Kisin/Bicommutant.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–45 | — | — | ⬜ | *not described yet* |
| 2 | [`eq_zero_of_p_pow_amaxImage`](02-eq_zero_of_p_pow_amaxImage.md) | lemma | 48–62 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `map_p_pow_mul`, `smul_mem_amaxImage`](03-map_p_pow_mul-and-1-more.md) | theorems | 65–75 | — | — | ⬜ | *not described yet* |
| 4 | [`ainfToBPlus`](04-ainfToBPlus.md) | abbrev | 78–81 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `theta_z_dvd_p`, `theta_z_ne_zero`](05-theta_z_dvd_p-and-1-more.md) | theorems | 84–93 | — | — | ⬜ | *not described yet* |
| 6 | [`bicommutant`](06-bicommutant.md) | def | 96–101 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `mem_bicommutant_iff`, `ainfToBPlus_mem_bicommutant`](07-mem_bicommutant_iff-and-1-more.md) | theorems | 104–114 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_extendToBPlus`](08-exists_extendToBPlus.md) | lemma | 117–195 | — | — | ⬜ | *not described yet* |
| 9 | [`extendToBPlus`](09-extendToBPlus.md) | def | 198–201 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `extendToBPlus_ainfToBPlus`, `extendToBPlus_mem_amaxImage`, `extendToBPlus_mul`](10-extendToBPlus_ainfToBPlus-and-2-more.md) | theorems | 204–222 | — | — | ⬜ | *not described yet* |
| 11 | [`extendedCoord`](11-extendedCoord.md) | abbrev | 225–229 | — | — | ⬜ | *not described yet* |
| 12 | [`eq_zero_of_map_ainfToBPlus_eq_zero`](12-eq_zero_of_map_ainfToBPlus_eq_zero.md) | lemma | 232–250 | — | — | ⬜ | *not described yet* |
| 13 | [`smul_extendToBPlus_mem_bicommutant`](13-smul_extendToBPlus_mem_bicommutant.md) | lemma | 253–281 | — | — | ⬜ | *not described yet* |
| 14 | [`extendedCoord_mem_bicommutant`](14-extendedCoord_mem_bicommutant.md) | lemma | 284–293 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_bicommutant_of_mul`](15-mem_bicommutant_of_mul.md) | lemma | 296–306 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_bicommutant_mul_p_eq_one`](16-exists_bicommutant_mul_p_eq_one.md) | lemma | 309–314 | — | — | ⬜ | *not described yet* |
| 17 | [`extendedCoord_oneIndex_eq_self`](17-extendedCoord_oneIndex_eq_self.md) | lemma | 317–335 | — | — | ⬜ | *not described yet* |
| 18 | [`adjoinEDivP`](18-adjoinEDivP.md) | def | 338–341 | — | — | ⬜ | *not described yet* |
| 19 | [`adjoinEDivP_le_bicommutant`](19-adjoinEDivP_le_bicommutant.md) | theorem | 344–348 | — | — | ⬜ | *not described yet* |
| 20 | [`adjoinEDivPClosure`](20-adjoinEDivPClosure.md) | def | 351–357 | — | — | ⬜ | *not described yet* |
| 21 | [`extendedCoord_oneIndex_aeval_mem_adjoinEDivP`](21-extendedCoord_oneIndex_aeval_mem_adjoinEDivP.md) | theorem | 360–396 | — | — | ⬜ | *not described yet* |
| 22 | [`adjoinEDivPClosure_eq_bicommutant`](22-adjoinEDivPClosure_eq_bicommutant.md) | theorem | 399–441 | — | — | ⬜ | *not described yet* |
| 23 | [`eventually_approx_sum_extendedCoord`](23-eventually_approx_sum_extendedCoord.md) | lemma | 444–481 | — | — | ⬜ | *not described yet* |
| 24 | [`frobEnd_mem_bicommutant`](24-frobEnd_mem_bicommutant.md) | lemma | 484–491 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_bicommutant_mul_phi_E_eq_one`](25-exists_bicommutant_mul_phi_E_eq_one.md) | lemma | 494–507 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_pow_mul_extendedCoord_eq_add`](26-exists_pow_mul_extendedCoord_eq_add.md) | lemma | 510–533 | — | — | ⬜ | *not described yet* |
| 27 | [`eventually_exists_pow_mul_eq_add_z_mul`](27-eventually_exists_pow_mul_eq_add_z_mul.md) | lemma | 536–563 | — | — | ⬜ | *not described yet* |
| 28 | [`z_dvd_sub`](28-z_dvd_sub.md) | lemma | 566–585 | — | — | ⬜ | *not described yet* |
| 29 | [`eq_zero_of_z_pow_dvd`](29-eq_zero_of_z_pow_dvd.md) | lemma | 588–598 | — | — | ⬜ | *not described yet* |
| 30 | [`dvd_of_dvd_E_pow_mul`](30-dvd_of_dvd_E_pow_mul.md) | lemma | 601–614 | — | — | ⬜ | *not described yet* |
| 31 | [`z_dvd_of_dvd_E_pow_mul`](31-z_dvd_of_dvd_E_pow_mul.md) | lemma | 617–631 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Kisin/Charts.lean`](../Charts.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/Crystalline/FixedRatios.lean`](../../Crystalline/FixedRatios.lean/README.md)
<!-- /frag:index -->
