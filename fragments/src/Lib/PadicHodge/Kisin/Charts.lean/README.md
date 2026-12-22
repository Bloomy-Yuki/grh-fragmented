<!-- frag:readme file src/Lib/PadicHodge/Kisin/Charts.lean -->
# `src/Lib/PadicHodge/Kisin/Charts.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 917 · **Fragments:** 49 · **Reviewed:** 0/49 · **Source:** [Charts.lean](../../../../../../src/Lib/PadicHodge/Kisin/Charts.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [`flatFq`](02-flatFq.md) | def | 63–67 | — | — | ⬜ | *not described yet* |
| 3 | [`card_flatFq`](03-card_flatFq.md) | lemma | 70–92 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `instance : Finite (flatFq f)`, `instance : Field (flatFq f)`, `WittFq`, `instance : Algebra (WittFq f) Ainf`](04-instance-Finite-flatFq-f-and-3-more.md) | definitions | 95–108 | — | — | ⬜ | *not described yet* |
| 5 | [`Chart`](05-Chart.md) | structure | 111–137 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_algHom_X_eq`](06-exists_algHom_X_eq.md) | lemma | 140–155 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_chart_of_pow_mul_eq_neg`](07-exists_chart_of_pow_mul_eq_neg.md) | lemma | 158–213 | — | — | ⬜ | *not described yet* |
| 8 | [`instance {f : ℕ+} : Module.Finite ℤ_[p] (WittFq f)`](08-instance-f-N-Module.Finite-Z_-p-WittFq-f.md) | instance | 216–229 | — | — | ⬜ | *not described yet* |
| 9 | [`WittFq.exists_smul_algebraMap_eq`](09-WittFq.exists_smul_algebraMap_eq.md) | lemma | 232–240 | — | — | ⬜ | *not described yet* |
| 10 | [`wittFq_map_residue_injective`](10-wittFq_map_residue_injective.md) | lemma | 243–248 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `FixesLambda`, `S`, `z`, `maxIdeal`, `FixesThetaZ`](11-FixesLambda-and-4-more.md) | definitions | 251–276 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `FixesThetaZ.fixesLambda`, `FixesThetaZ.smul_theta_z`, `fixesThetaZ_iff`](12-FixesThetaZ.fixesLambda-and-2-more.md) | theorems | 279–290 | — | — | ⬜ | *not described yet* |
| 13 | [`IsChartOf`](13-IsChartOf.md) | def | 293–296 | — | — | ⬜ | *not described yet* |
| 14 | [`z_eq_teichmuller`](14-z_eq_teichmuller.md) | lemma | 299–299 | — | — | ⬜ | *not described yet* |
| 15 | [`instance : NeZero c.e`](15-instance-NeZero-c.e.md) | instance | 302–307 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `exists_z_dvd_xi_sub_p_mul`, `not_p_dvd_z`](16-exists_z_dvd_xi_sub_p_mul-and-1-more.md) | theorems | 310–322 | — | — | ⬜ | *not described yet* |
| 17 | [`seriesMap_injective`](17-seriesMap_injective.md) | lemma | 325–348 | — | — | ⬜ | *not described yet* |
| 18 | [`seriesEquiv`](18-seriesEquiv.md) | def | 351–354 | — | — | ⬜ | *not described yet* |
| 19 | [`coe_seriesEquiv_apply`](19-coe_seriesEquiv_apply.md) | lemma | 357–357 | — | — | ⬜ | *not described yet* |
| 20 | [`E`](20-E.md) | def | 360–362 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `associated_E_xi`, `theta_E`, `z_dvd_E_sub_p`, `seriesEquiv_symm_z`, `seriesEquiv_X`, `seriesEquiv_symm_sub`, `z_pow_mem_span`](21-associated_E_xi-and-6-more.md) | theorems | 365–388 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_eq_const_add_z_mul`](22-exists_eq_const_add_z_mul.md) | lemma | 391–399 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : c.maxIdeal.IsMaximal`](23-instance-c.maxIdeal.IsMaximal.md) | instance | 402–413 | — | — | ⬜ | *not described yet* |
| 24 | [`instance : IsAdicComplete c.maxIdeal c.S`](24-instance-IsAdicComplete-c.maxIdeal-c.S.md) | instance | 416–436 | — | — | ⬜ | *not described yet* |
| 25 | [`maxIdeal_pow_smul_top_eq_restrictScalars`](25-maxIdeal_pow_smul_top_eq_restrictScalars.md) | lemma | 439–445 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_maxIdeal_pow_le`](26-exists_maxIdeal_pow_le.md) | lemma | 448–463 | — | — | ⬜ | *not described yet* |
| 27 | [`instance : IsHausdorff c.maxIdeal Ainf`](27-instance-IsHausdorff-c.maxIdeal-Ainf.md) | instance | 466–473 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_adicBasis_coord_eq_self`](28-exists_adicBasis_coord_eq_self.md) | lemma | 476–507 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `adicBasis`, `oneIndex`, `coord₀`](29-adicBasis-and-2-more.md) | definitions | 510–522 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `coord₀_coe`, `dvd_iff_coe_dvd`](30-coord0_coe-and-1-more.md) | theorems | 525–535 | — | — | ⬜ | *not described yet* |
| 31 | [`frobEnd_mem`](31-frobEnd_mem.md) | lemma | 538–559 | — | — | ⬜ | *not described yet* |
| 32 | [Short definitions: `φ`, `frobE`](32-fragment-and-1-more.md) | definitions | 562–568 | — | — | ⬜ | *not described yet* |
| 33 | [`coe_phi_apply`](33-coe_phi_apply.md) | lemma | 571–572 | — | — | ⬜ | *not described yet* |
| 34 | [`coe_phi_pow`](34-coe_phi_pow.md) | lemma | 575–583 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `phi_pow_z`, `z_dvd_frobE_sub_p`](35-phi_pow_z-and-1-more.md) | theorems | 586–597 | — | — | ⬜ | *not described yet* |
| 36 | [`dvd_smul_sub_of_fixesLambda`](36-dvd_smul_sub_of_fixesLambda.md) | lemma | 600–618 | — | — | ⬜ | *not described yet* |
| 37 | [`smul_theta_of_fixesThetaZ`](37-smul_theta_of_fixesThetaZ.md) | lemma | 621–629 | — | — | ⬜ | *not described yet* |
| 38 | [`weierstrass_division`](38-weierstrass_division.md) | lemma | 632–669 | — | — | ⬜ | *not described yet* |
| 39 | [`exists_dvd_sub_sum_z_pow`](39-exists_dvd_sub_sum_z_pow.md) | lemma | 672–682 | — | — | ⬜ | *not described yet* |
| 40 | [`thetaPhiInv`](40-thetaPhiInv.md) | def | 685–709 | — | — | ⬜ | *not described yet* |
| 41 | [`thetaPhiInv_succ`](41-thetaPhiInv_succ.md) | lemma | 712–715 | — | — | ⬜ | *not described yet* |
| 42 | [`mk_thetaPhiInv_eq_coeff`](42-mk_thetaPhiInv_eq_coeff.md) | lemma | 718–730 | — | — | ⬜ | *not described yet* |
| 43 | [`thetaPhiInv_smul`](43-thetaPhiInv_smul.md) | lemma | 733–743 | — | — | ⬜ | *not described yet* |
| 44 | [`frobE_dvd_iff`](44-frobE_dvd_iff.md) | lemma | 746–759 | — | — | ⬜ | *not described yet* |
| 45 | [`eq_zero_of_forall_thetaPhiInv_eq_zero`](45-eq_zero_of_forall_thetaPhiInv_eq_zero.md) | lemma | 762–777 | — | — | ⬜ | *not described yet* |
| 46 | [`exists_frobE_dvd_sub_of_dvd`](46-exists_frobE_dvd_sub_of_dvd.md) | lemma | 780–795 | — | — | ⬜ | *not described yet* |
| 47 | [`thetaPhiInvS`](47-thetaPhiInvS.md) | abbrev | 798–800 | — | — | ⬜ | *not described yet* |
| 48 | [`mem_of_fixed_thetaPhiInvS`](48-mem_of_fixed_thetaPhiInvS.md) | lemma | 803–839 | — | — | ⬜ | *not described yet* |
| 49 | [`eventually_exists_coeff_eq_of_fixed`](49-eventually_exists_coeff_eq_of_fixed.md) | lemma | 842–917 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/PeriodRings/DeRhamPeriods.lean`](../../PeriodRings/DeRhamPeriods.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/Kisin/Bicommutant.lean`](../Bicommutant.lean/README.md) · [`src/Lib/PadicHodge/Kisin/KummerChartExistence.lean`](../KummerChartExistence.lean/README.md)
<!-- /frag:index -->
