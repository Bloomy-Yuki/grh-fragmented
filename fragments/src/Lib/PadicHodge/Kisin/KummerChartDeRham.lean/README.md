<!-- frag:readme file src/Lib/PadicHodge/Kisin/KummerChartDeRham.lean -->
# `src/Lib/PadicHodge/Kisin/KummerChartDeRham.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 530 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [KummerChartDeRham.lean](../../../../../../src/Lib/PadicHodge/Kisin/KummerChartDeRham.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `galMonoid`, `zTau`](02-galMonoid-and-1-more.md) | definitions | 50–58 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `val_frobE`, `not_p_dvd_val_frobE`](03-val_frobE-and-1-more.md) | theorems | 61–72 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `frobEUnit`, `zTauUnit`](04-frobEUnit-and-1-more.md) | definitions | 75–85 | — | — | ⬜ | *not described yet* |
| 5 | [`frobE_ne_zero`](05-frobE_ne_zero.md) | lemma | 88–91 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_derivative_dvd_p_pow`](06-exists_derivative_dvd_p_pow.md) | lemma | 94–159 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : OverGp k.subgroup p`](07-instance-OverGp-k.subgroup-p.md) | instance | 162–167 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `not_frobE_dvd_p`, `frobE_dvd_phi_pow_tau`](08-not_frobE_dvd_p-and-1-more.md) | theorems | 170–177 | — | — | ⬜ | *not described yet* |
| 9 | [`not_frobE_dvd_frobE_of_ne`](09-not_frobE_dvd_frobE_of_ne.md) | lemma | 180–192 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `smul_phi_pow_comm`, `phi_pow_smul_z`, `zTau_dvd_phi_pow_smul`, `not_frobE_dvd_zTau`](10-smul_phi_pow_comm-and-3-more.md) | theorems | 195–217 | — | — | ⬜ | *not described yet* |
| 11 | [`zTau_mul_E_dvd_smul_sub`](11-zTau_mul_E_dvd_smul_sub.md) | lemma | 220–257 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `phiInvToBdR`, `KummerChart.valueField`](12-phiInvToBdR-and-1-more.md) | definitions | 260–280 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `phiInvToBdR_eq_zero_iff`, `smul_mem_hodgeFil`](13-phiInvToBdR_eq_zero_iff-and-1-more.md) | theorems | 283–295 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `instance : MulSemiringAction k.galMonoid BdR`, `instance : SMulDistribClass k.galMonoid Ainf BdR`](14-instance-MulSemiringAction-k.galMonoid-BdR-and-1-more.md) | definitions | 298–307 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `smul_phiInvToBdR`, `galMonoid_smul_mem_hodgeFil`, `phiInvToBdR_mem_hodgeFil_one_iff`](15-smul_phiInvToBdR-and-2-more.md) | theorems | 310–324 | — | — | ⬜ | *not described yet* |
| 16 | [`mul_mem_hodgeFil_iff_of_not_frobE_dvd`](16-mul_mem_hodgeFil_iff_of_not_frobE_dvd.md) | lemma | 327–340 | — | — | ⬜ | *not described yet* |
| 17 | [`phiInvToBdR_frobE_zpow_mem_hodgeFil`](17-phiInvToBdR_frobE_zpow_mem_hodgeFil.md) | lemma | 343–352 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `phiInvToBdR_mem_valueField`, `algebraMap_bicommutant_mem_valueField`](18-phiInvToBdR_mem_valueField-and-1-more.md) | theorems | 355–361 | — | — | ⬜ | *not described yet* |
| 19 | [`valueField_eq_adjoin_union`](19-valueField_eq_adjoin_union.md) | lemma | 364–373 | — | — | ⬜ | *not described yet* |
| 20 | [`algebraMap_ainf_eq_algebraMap_bicommutant`](20-algebraMap_ainf_eq_algebraMap_bicommutant.md) | lemma | 376–381 | — | — | ⬜ | *not described yet* |
| 21 | [`valueField_zero_le`](21-valueField_zero_le.md) | lemma | 384–394 | — | — | ⬜ | *not described yet* |
| 22 | [`mem_hodgeFil_zero_and_mem_valueField_zero_of_fixed`](22-mem_hodgeFil_zero_and_mem_valueField_zero_of_fixed.md) | lemma | 397–406 | — | — | ⬜ | *not described yet* |
| 23 | [`coord₀_one`](23-coord0_one.md) | lemma | 409–410 | — | — | ⬜ | *not described yet* |
| 24 | [`sum_phiInvToBdR_map_mul_mem_of_mem_valueField`](24-sum_phiInvToBdR_map_mul_mem_of_mem_valueField.md) | lemma | 413–482 | — | — | ⬜ | *not described yet* |
| 25 | [`smul_sub_mem_hodgeFil_of_valueField`](25-smul_sub_mem_hodgeFil_of_valueField.md) | lemma | 485–530 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Kisin/PeriodMatrixBasis.lean`](../PeriodMatrixBasis.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/Kisin/Modules.lean`](../Modules.lean/README.md)
<!-- /frag:index -->
