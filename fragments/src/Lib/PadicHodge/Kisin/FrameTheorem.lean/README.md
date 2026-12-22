<!-- frag:readme file src/Lib/PadicHodge/Kisin/FrameTheorem.lean -->
# `src/Lib/PadicHodge/Kisin/FrameTheorem.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1146 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [FrameTheorem.lean](../../../../../../src/Lib/PadicHodge/Kisin/FrameTheorem.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–99 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_functional_extend`](02-exists_functional_extend.md) | lemma | 102–115 | — | — | ⬜ | *not described yet* |
| 3 | [`equivariant_iff_basisValues`](03-equivariant_iff_basisValues.md) | lemma | 118–151 | — | — | ⬜ | *not described yet* |
| 4 | [`kisinAinf_le_fracSpan`](04-kisinAinf_le_fracSpan.md) | lemma | 154–158 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `instance : IsTorsionFree Ainf L.Ambient`, `latticeVec`](05-instance-IsTorsionFree-Ainf-L.Ambient-and-1-more.md) | definitions | 161–175 | — | — | ⬜ | *not described yet* |
| 6 | [`ainfLattice_eq_range_latticeVec`](06-ainfLattice_eq_range_latticeVec.md) | lemma | 178–179 | — | — | ⬜ | *not described yet* |
| 7 | [`frobPowToBdR`](07-frobPowToBdR.md) | def | 182–184 | — | — | ⬜ | *not described yet* |
| 8 | [`Frame`](08-Frame.md) | structure | 187–229 | — | — | ⬜ | *not described yet* |
| 9 | [`nonempty_frame`](09-nonempty_frame.md) | lemma | 232–249 | — | — | ⬜ | *not described yet* |
| 10 | [`comb`](10-comb.md) | def | 252–257 | — | — | ⬜ | *not described yet* |
| 11 | [`smul_comb_eq_latticeVec`](11-smul_comb_eq_latticeVec.md) | lemma | 260–273 | — | — | ⬜ | *not described yet* |
| 12 | [`tau_pow_smul_sum_eq_latticeVec`](12-tau_pow_smul_sum_eq_latticeVec.md) | lemma | 276–282 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_forms_iff`](13-mem_forms_iff.md) | lemma | 285–303 | — | — | ⬜ | *not described yet* |
| 14 | [`coord_mem_hodgeFil_zero_and_mem_valueField`](14-coord_mem_hodgeFil_zero_and_mem_valueField.md) | lemma | 306–312 | — | — | ⬜ | *not described yet* |
| 15 | [`frobE_pow_smul_apply_comb`](15-frobE_pow_smul_apply_comb.md) | lemma | 315–343 | — | — | ⬜ | *not described yet* |
| 16 | [`frobE_pow_mul_apply_smul_n`](16-frobE_pow_mul_apply_smul_n.md) | lemma | 346–354 | — | — | ⬜ | *not described yet* |
| 17 | [`n_mem_kisinAinf`](17-n_mem_kisinAinf.md) | lemma | 357–371 | — | — | ⬜ | *not described yet* |
| 18 | [`phi_pow_smul_n_mem_valueFieldPoints`](18-phi_pow_smul_n_mem_valueFieldPoints.md) | lemma | 374–394 | — | — | ⬜ | *not described yet* |
| 19 | [`phiInvToBdR_frobE_pow_mul_mem_of_forall_crysForms`](19-phiInvToBdR_frobE_pow_mul_mem_of_forall_crysForms.md) | lemma | 397–436 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_comb_eq_tau_pow_smul_of_mem_ainfLattice`](20-exists_comb_eq_tau_pow_smul_of_mem_ainfLattice.md) | lemma | 439–448 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_map_smul_eq_zero_of_sum_smul_eq_zero`](21-sum_map_smul_eq_zero_of_sum_smul_eq_zero.md) | lemma | 451–476 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `exists_smul_comb_eq_of_dvd`, `comb_phi_pow_smul`](22-exists_smul_comb_eq_of_dvd-and-1-more.md) | theorems | 479–492 | — | — | ⬜ | *not described yet* |
| 23 | [`tau_dvd_of_forall_crysForms`](23-tau_dvd_of_forall_crysForms.md) | lemma | 495–518 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_comb_eq_of_exists_comb_eq_tau_pow_smul`](24-exists_comb_eq_of_exists_comb_eq_tau_pow_smul.md) | lemma | 521–542 | — | — | ⬜ | *not described yet* |
| 25 | [`span_n_eq_kisinAinf`](25-span_n_eq_kisinAinf.md) | lemma | 545–556 | — | — | ⬜ | *not described yet* |
| 26 | [`span_phi_pow_smul_n_eq_valueFieldPoints`](26-span_phi_pow_smul_n_eq_valueFieldPoints.md) | lemma | 559–583 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `linearIndependent_n`, `comb_zero_apply`, `span_n_eq_kisinModule`](27-linearIndependent_n-and-2-more.md) | theorems | 586–602 | — | — | ⬜ | *not described yet* |
| 28 | [`pow_smul_mem_span_of_mem_valueFieldPoints`](28-pow_smul_mem_span_of_mem_valueFieldPoints.md) | lemma | 605–648 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_mem_bicommutant_of_mem_kisinModule`](29-exists_mem_bicommutant_of_mem_kisinModule.md) | lemma | 651–673 | — | — | ⬜ | *not described yet* |
| 30 | [`mem_smul_kisinAinf_of_forall_crysForms`](30-mem_smul_kisinAinf_of_forall_crysForms.md) | lemma | 676–702 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `tau_pow_smul_mem_ainfLattice_of_mem_kisinAinf`, `tau_pow_smul_mem_kisinAinf_of_mem_ainfLattice`](31-tau_pow_smul_mem_ainfLattice_of_mem_kisinAinf-and-1-more.md) | theorems | 705–719 | — | — | ⬜ | *not described yet* |
| 32 | [`frobEUnit_pow_smul_phi_smul_mem_kisinModule`](32-frobEUnit_pow_smul_phi_smul_mem_kisinModule.md) | lemma | 722–737 | — | — | ⬜ | *not described yet* |
| 33 | [`FrameProperties`](33-FrameProperties.md) | structure | 740–787 | — | — | ⬜ | *not described yet* |
| 34 | [`frame_theorem`](34-frame_theorem.md) | theorem | 790–813 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `kisinAinf_eq_span_kisinModule`, `exists_mem_bicommutant_pow_smul_eq_of_mem_kisinModule`, `mem_smul_kisinAinf_of_crysForms`, `tau_pow_jumpBound_smul_mem_ainfLattice_of_mem_kisinAinf`, `tau_pow_jumpBound_smul_mem_kisinAinf_of_mem_ainfLattice`, `exists_span_eq_kisinModule_linearIndependent`](35-kisinAinf_eq_span_kisinModule-and-5-more.md) | theorems | 816–869 | — | — | ⬜ | *not described yet* |
| 36 | [`valueFieldPoints_frobKisinAinf_eq_span`](36-valueFieldPoints_frobKisinAinf_eq_span.md) | lemma | 872–888 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `mem_kisinAinf_of_mem_kisinModule`, `mem_saturateBy_of_mem_kisinAinf`, `free_kisinModule`](37-mem_kisinAinf_of_mem_kisinModule-and-2-more.md) | theorems | 891–909 | — | — | ⬜ | *not described yet* |
| 38 | [`saturateBy_tau_span_kisinModule`](38-saturateBy_tau_span_kisinModule.md) | lemma | 912–926 | — | — | ⬜ | *not described yet* |
| 39 | [`mem_kisinAinf_iff_crysForms`](39-mem_kisinAinf_iff_crysForms.md) | theorem | 929–962 | — | — | ⬜ | *not described yet* |
| 40 | [`apply_sum_sub_coord₀_smul_eq_zero_of_mem_crysForms`](40-apply_sum_sub_coord0_smul_eq_zero_of_mem_crysForms.md) | lemma | 965–1009 | — | — | ⬜ | *not described yet* |
| 41 | [`mem_kisinModule_iff_crysForms`](41-mem_kisinModule_iff_crysForms.md) | theorem | 1012–1063 | — | — | ⬜ | *not described yet* |
| 42 | [`pow_smul_gal_sub_mem_span_of_dvd`](42-pow_smul_gal_sub_mem_span_of_dvd.md) | lemma | 1066–1113 | — | — | ⬜ | *not described yet* |
| 43 | [`conjForm_mem_forms`](43-conjForm_mem_forms.md) | lemma | 1116–1122 | — | — | ⬜ | *not described yet* |
| 44 | [`smul_mem_kisinAinf`](44-smul_mem_kisinAinf.md) | lemma | 1125–1146 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Kisin/Modules.lean`](../Modules.lean/README.md) · [`src/Lib/PadicHodge/Kisin/PeriodMatrixFrame.lean`](../PeriodMatrixFrame.lean/README.md) · [`src/Lib/PadicHodge/RadiusLemma.lean`](../../RadiusLemma.lean/README.md)

**Used by files:** [`src/New/Congruences/Lifting/ExponentLattices.lean`](../../../../New/Congruences/Lifting/ExponentLattices.lean/README.md)
<!-- /frag:index -->
