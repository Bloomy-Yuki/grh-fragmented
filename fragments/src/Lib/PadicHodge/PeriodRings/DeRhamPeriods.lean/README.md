<!-- frag:readme file src/Lib/PadicHodge/PeriodRings/DeRhamPeriods.lean -->
# `src/Lib/PadicHodge/PeriodRings/DeRhamPeriods.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 494 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [DeRhamPeriods.lean](../../../../../../src/Lib/PadicHodge/PeriodRings/DeRhamPeriods.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`iterate_frobEnd_teichmuller`](02-iterate_frobEnd_teichmuller.md) | lemma | 59–64 | — | — | ⬜ | *not described yet* |
| 3 | [`pow_p_pow_sub_mem_of_xi_dvd`](03-pow_p_pow_sub_mem_of_xi_dvd.md) | lemma | 67–75 | — | — | ⬜ | *not described yet* |
| 4 | [`mu_sq_dvd_smul_mu_sub`](04-mu_sq_dvd_smul_mu_sub.md) | lemma | 78–120 | — | — | ⬜ | *not described yet* |
| 5 | [`Amax.exists_sub_mul_frobEnd_eq`](05-Amax.exists_sub_mul_frobEnd_eq.md) | lemma | 123–148 | — | — | ⬜ | *not described yet* |
| 6 | [`frobEnd_eq_smul`](06-frobEnd_eq_smul.md) | lemma | 151–155 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_tPeriod`](07-exists_tPeriod.md) | lemma | 158–217 | — | — | ⬜ | *not described yet* |
| 8 | [`tPeriodAmax`](08-tPeriodAmax.md) | def | 220–222 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `associated_mu_mul_p_tPeriodAmax`, `frobEnd_tPeriodAmax`, `smul_tPeriodAmax`](09-associated_mu_mul_p_tPeriodAmax-and-2-more.md) | theorems | 225–242 | — | — | ⬜ | *not described yet* |
| 10 | [`tPeriod`](10-tPeriod.md) | def | 245–246 | — | — | ⬜ | *not described yet* |
| 11 | [`tPeriod_def`](11-tPeriod_def.md) | lemma | 249–251 | — | — | ⬜ | *not described yet* |
| 12 | [`instance : SMulCommClass FrobGal ℚ_[p] Bmax`](12-instance-SMulCommClass-FrobGal-Q_-p-Bmax.md) | instance | 254–273 | — | — | ⬜ | *not described yet* |
| 13 | [`actBdRPlus`](13-actBdRPlus.md) | instance | 276–285 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `instance : SMulDistribClass (Gp p) R BdRPlus`, `BdR`](14-instance-SMulDistribClass-Gp-p-R-BdRPlus-and-1-more.md) | definitions | 288–295 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `instance : CharZero BdR`, `actBdR`, `instance : SMulDistribClass (Gp p) R BdR`, `instance : Algebra Bmax BdR`, `instance : IsScalarTower R Bmax BdR`, `instance : FaithfulSMul Bmax BdR`](15-instance-CharZero-BdR-and-5-more.md) | definitions | 298–323 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `instance : Algebra (PadicAlgCl p) BdRPlus`, `instance : IsScalarTower ℤ_[p] (PadicAlgCl p) BdRPlus`](16-instance-Algebra-PadicAlgCl-p-BdRPlus-and-1-more.md) | definitions | 326–337 | — | — | ⬜ | *not described yet* |
| 17 | [`BdRPlus.associated_xi_tPeriod`](17-BdRPlus.associated_xi_tPeriod.md) | lemma | 340–352 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `smul_tPeriod`, `thetaBdR_algebraMap_padicAlgCl`](18-smul_tPeriod-and-1-more.md) | theorems | 355–369 | — | — | ⬜ | *not described yet* |
| 19 | [`thetaBdR_smul`](19-thetaBdR_smul.md) | lemma | 372–382 | — | — | ⬜ | *not described yet* |
| 20 | [`instance : SMulDistribClass (Gp p) Bmax BdR`](20-instance-SMulDistribClass-Gp-p-Bmax-BdR.md) | instance | 385–388 | — | — | ⬜ | *not described yet* |
| 21 | [`BdR.smul_algebraMap_padicAlgCl`](21-BdR.smul_algebraMap_padicAlgCl.md) | lemma | 391–410 | — | — | ⬜ | *not described yet* |
| 22 | [`isUnit_coe_Bmax_of_dvd_mu`](22-isUnit_coe_Bmax_of_dvd_mu.md) | lemma | 413–415 | — | — | ⬜ | *not described yet* |
| 23 | [`Bmax.exists_coe_eq_sub`](23-Bmax.exists_coe_eq_sub.md) | lemma | 418–435 | — | — | ⬜ | *not described yet* |
| 24 | [`Bmax.exists_frobEnd_sub_eq_and_coe_eq`](24-Bmax.exists_frobEnd_sub_eq_and_coe_eq.md) | lemma | 438–473 | — | — | ⬜ | *not described yet* |
| 25 | [`Bmax.fundamental_sequence_surjective`](25-Bmax.fundamental_sequence_surjective.md) | lemma | 476–494 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/DecompositionCyclotomic.lean`](../../../ClassField/Places/DecompositionCyclotomic.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/CrystallineRings.lean`](../CrystallineRings.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/Crystalline/Basic.lean`](../../Crystalline/Basic.lean/README.md) · [`src/Lib/PadicHodge/Kisin/Charts.lean`](../../Kisin/Charts.lean/README.md)
<!-- /frag:index -->
