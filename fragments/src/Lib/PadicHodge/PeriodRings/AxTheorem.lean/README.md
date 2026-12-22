<!-- frag:readme file src/Lib/PadicHodge/PeriodRings/AxTheorem.lean -->
# `src/Lib/PadicHodge/PeriodRings/AxTheorem.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 594 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [AxTheorem.lean](../../../../../../src/Lib/PadicHodge/PeriodRings/AxTheorem.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`tiltMap`](02-tiltMap.md) | def | 58–63 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `coeff_tiltMap`, `tiltMap_id`, `tiltMap_comp`](03-coeff_tiltMap-and-2-more.md) | theorems | 66–89 | — | — | ⬜ | *not described yet* |
| 4 | [`wittVector_ringHom_ext_of_teichmuller`](04-wittVector_ringHom_ext_of_teichmuller.md) | lemma | 92–106 | — | — | ⬜ | *not described yet* |
| 5 | [`untilt_tiltMap`](05-untilt_tiltMap.md) | lemma | 109–122 | — | — | ⬜ | *not described yet* |
| 6 | [`fontaineTheta_map_tiltMap`](06-fontaineTheta_map_tiltMap.md) | lemma | 125–133 | — | — | ⬜ | *not described yet* |
| 7 | [`untilt_dvd_iff`](07-untilt_dvd_iff.md) | lemma | 136–169 | — | — | ⬜ | *not described yet* |
| 8 | [`untilt_eq_zero_iff`](08-untilt_eq_zero_iff.md) | lemma | 172–178 | — | — | ⬜ | *not described yet* |
| 9 | [`untilt_surjective_of_isAbsIntegrallyClosed`](09-untilt_surjective_of_isAbsIntegrallyClosed.md) | lemma | 181–193 | — | — | ⬜ | *not described yet* |
| 10 | [`fontaineTheta_surjective_of_isAbsIntegrallyClosed`](10-fontaineTheta_surjective_of_isAbsIntegrallyClosed.md) | lemma | 196–203 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `instance : IsDomain (PreTilt R p)`, `instance : ValuationRing (PreTilt R p)`, `Gp`, `OC`, `intQpBar`](11-instance-IsDomain-PreTilt-R-p-and-4-more.md) | definitions | 206–239 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `Selmer.valuation_intQpBar_le_iff`, `Selmer.valuation_intQpBar_lt_one_iff`](12-Selmer.valuation_intQpBar_le_iff-and-1-more.md) | theorems | 242–254 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `instance : IsIsometricSMul (Gp p) (PadicAlgCl p)`, `instance : UniformContinuousConstSMul (Gp p) (PadicAlgCl p)`, `instance : IsIsometricSMul (Gp p) ℂ_[p]`](13-instance-IsIsometricSMul-Gp-p-PadicAlgCl-p-and-2-more.md) | definitions | 257–266 | — | — | ⬜ | *not described yet* |
| 14 | [`smul_coe_Cp`](14-smul_coe_Cp.md) | lemma | 269–270 | — | — | ⬜ | *not described yet* |
| 15 | [`instance : ContinuousSMul (Gp p) ℂ_[p]`](15-instance-ContinuousSMul-Gp-p-C_-p.md) | instance | 273–280 | — | — | ⬜ | *not described yet* |
| 16 | [`completionAction`](16-completionAction.md) | instance | 283–287 | — | — | ⬜ | *not described yet* |
| 17 | [`norm_smul_Cp`](17-norm_smul_Cp.md) | lemma | 290–291 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `instance : UniformContinuousConstSMul ℤ_[p] (PadicAlgCl p)`, `instance : MulSemiringAction (Gp p) OC`](18-instance-UniformContinuousConstSMul-Z_-p-PadicAlgC-and-1-more.md) | definitions | 294–300 | — | — | ⬜ | *not described yet* |
| 19 | [`OC.coe_smul`](19-OC.coe_smul.md) | lemma | 303–304 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `cyclotomicGp`, `instance : Fact ¬IsUnit (p : OC)`](20-cyclotomicGp-and-1-more.md) | definitions | 307–314 | — | — | ⬜ | *not described yet* |
| 21 | [`OC.exists_dvd_pow`](21-OC.exists_dvd_pow.md) | lemma | 317–325 | — | — | ⬜ | *not described yet* |
| 22 | [`instance : Away (p : OC) ℂ_[p]`](22-instance-Away-p-OC-C_-p.md) | instance | 328–335 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : IsAdicComplete (span {(p : OC)}) OC`](23-instance-IsAdicComplete-span-p-OC-OC.md) | instance | 338–350 | — | — | ⬜ | *not described yet* |
| 24 | [`instance : IsAbsIntegrallyClosed OC`](24-instance-IsAbsIntegrallyClosed-OC.md) | instance | 353–359 | — | — | ⬜ | *not described yet* |
| 25 | [`norm_pow_sub_one_le_norm_sub_one`](25-norm_pow_sub_one_le_norm_sub_one.md) | lemma | 362–384 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_zeta_sub_one_pow`](26-norm_zeta_sub_one_pow.md) | lemma | 387–402 | — | — | ⬜ | *not described yet* |
| 27 | [`pow_le_norm_aeval`](27-pow_le_norm_aeval.md) | lemma | 405–419 | — | — | ⬜ | *not described yet* |
| 28 | [`axRadius`](28-axRadius.md) | def | 422–426 | — | — | ⬜ | *not described yet* |
| 29 | [`axRadius_zero`](29-axRadius_zero.md) | lemma | 429–429 | — | — | ⬜ | *not described yet* |
| 30 | [`axRadius_succ_pow`](30-axRadius_succ_pow.md) | lemma | 432–446 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `div_le_axRadius`, `axRadius_nonneg`](31-div_le_axRadius-and-1-more.md) | theorems | 449–454 | — | — | ⬜ | *not described yet* |
| 32 | [`inv_le_norm_natCast_padic`](32-inv_le_norm_natCast_padic.md) | lemma | 457–464 | — | — | ⬜ | *not described yet* |
| 33 | [`axRadius_succ_le_norm_sub_of_mem`](33-axRadius_succ_le_norm_sub_of_mem.md) | lemma | 467–525 | — | — | ⬜ | *not described yet* |
| 34 | [`axRadius_le_norm_sub_of_mem`](34-axRadius_le_norm_sub_of_mem.md) | lemma | 528–546 | — | — | ⬜ | *not described yet* |
| 35 | [`ax_mem_closure_fixedField`](35-ax_mem_closure_fixedField.md) | lemma | 549–571 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_algebraic_of_fixed_near_one`](36-exists_algebraic_of_fixed_near_one.md) | lemma | 574–594 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/ProfiniteGalois.lean`](../../../ClassField/Places/ProfiniteGalois.lean/README.md) · [`src/Lib/General/Algebra/AbsIntegrallyClosed.lean`](../../../General/Algebra/AbsIntegrallyClosed.lean/README.md) · [`src/Lib/General/Algebra/AdicCompletion.lean`](../../../General/Algebra/AdicCompletion.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Places/DecompositionCompletion.lean`](../../../ClassField/Places/DecompositionCompletion.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/Ainf.lean`](../Ainf.lean/README.md)
<!-- /frag:index -->
