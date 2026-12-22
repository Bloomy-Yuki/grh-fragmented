<!-- frag:readme file src/New/Spanning/Unfolding/Moments.lean -->
# `src/New/Spanning/Unfolding/Moments.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1319 · **Fragments:** 40 · **Reviewed:** 0/40 · **Source:** [Moments.lean](../../../../../../src/New/Spanning/Unfolding/Moments.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [`_root_.New.IsCentralProj.isSymmetricProjection`](02-_root_.New.IsCentralProj.isSymmetricProjection.md) | lemma | 71–81 | — | — | ⬜ | *not described yet* |
| 3 | [`HasAmplitudeBlocks`](03-HasAmplitudeBlocks.md) | def | 84–100 | — | — | ⬜ | *not described yet* |
| 4 | [`hasAmplitudeBlocks_smul_of_inner_eq`](04-hasAmplitudeBlocks_smul_of_inner_eq.md) | lemma | 103–127 | — | — | ⬜ | *not described yet* |
| 5 | [`HasAmplitudeBlocks.hilbertSchmidtNorm_sq_eq_secondMoment`](05-HasAmplitudeBlocks.hilbertSchmidtNorm_sq_eq_secondMoment.md) | lemma | 130–156 | — | — | ⬜ | *not described yet* |
| 6 | [`besselTranslate`](06-besselTranslate.md) | def | 159–171 | — | — | ⬜ | *not described yet* |
| 7 | [`besselTranslate_eq_zero`](07-besselTranslate_eq_zero.md) | lemma | 174–181 | — | — | ⬜ | *not described yet* |
| 8 | [`besselTranslate_apply`](08-besselTranslate_apply.md) | lemma | 184–203 | — | — | ⬜ | *not described yet* |
| 9 | [`besselTranslate_one`](09-besselTranslate_one.md) | lemma | 206–212 | — | — | ⬜ | *not described yet* |
| 10 | [`besselTranslate_mul`](10-besselTranslate_mul.md) | lemma | 215–238 | — | — | ⬜ | *not described yet* |
| 11 | [`besselTranslate_mul_left`](11-besselTranslate_mul_left.md) | lemma | 241–251 | — | — | ⬜ | *not described yet* |
| 12 | [`adjoint_besselTranslate`](12-adjoint_besselTranslate.md) | lemma | 254–264 | — | — | ⬜ | *not described yet* |
| 13 | [`hilbertSchmidtNorm_besselTranslate_comp`](13-hilbertSchmidtNorm_besselTranslate_comp.md) | lemma | 267–286 | — | — | ⬜ | *not described yet* |
| 14 | [`trace_besselTranslate`](14-trace_besselTranslate.md) | lemma | 289–300 | — | — | ⬜ | *not described yet* |
| 15 | [`HasAmplitudeBlocks.adjoint_comp_rep_mul_right`](15-HasAmplitudeBlocks.adjoint_comp_rep_mul_right.md) | lemma | 303–352 | — | — | ⬜ | *not described yet* |
| 16 | [`HasAmplitudeBlocks.rep_comp_eq_comp_besselTranslate`](16-HasAmplitudeBlocks.rep_comp_eq_comp_besselTranslate.md) | lemma | 355–388 | — | — | ⬜ | *not described yet* |
| 17 | [`HasAmplitudeBlocks.adjoint_comp_rep_mul_left`](17-HasAmplitudeBlocks.adjoint_comp_rep_mul_left.md) | lemma | 391–415 | — | — | ⬜ | *not described yet* |
| 18 | [`HasAmplitudeBlocks.hilbertSchmidtNorm_sub_besselTranslate_sq`](18-HasAmplitudeBlocks.hilbertSchmidtNorm_sub_besselTranslate_sq.md) | lemma | 418–451 | — | — | ⬜ | *not described yet* |
| 19 | [`HasAmplitudeBlocks.sum_hilbertSchmidtNorm_sub_besselTranslate_sq_le`](19-HasAmplitudeBlocks.sum_hilbertSchmidtNorm_sub_besselTranslat.md) | theorem | 454–480 | — | — | ⬜ | *not described yet* |
| 20 | [`le_sourceDim_div_of_card_nsmul_le`](20-le_sourceDim_div_of_card_nsmul_le.md) | lemma | 483–493 | — | — | ⬜ | *not described yet* |
| 21 | [`HasAmplitudeBlocks.hilbertSchmidtNorm_sub_one_sq_le`](21-HasAmplitudeBlocks.hilbertSchmidtNorm_sub_one_sq_le.md) | theorem | 496–536 | — | — | ⬜ | *not described yet* |
| 22 | [`hilbertSchmidtNorm_one_sq_eq_sourceDim`](22-hilbertSchmidtNorm_one_sq_eq_sourceDim.md) | lemma | 539–545 | — | — | ⬜ | *not described yet* |
| 23 | [`HasAmplitudeBlocks.hilbertSchmidtNorm_adjoint_comp_sq_le`](23-HasAmplitudeBlocks.hilbertSchmidtNorm_adjoint_comp_sq_le.md) | lemma | 548–581 | — | — | ⬜ | *not described yet* |
| 24 | [`HasAmplitudeBlocks.sum_hilbertSchmidtNorm_sq_le`](24-HasAmplitudeBlocks.sum_hilbertSchmidtNorm_sq_le.md) | theorem | 584–614 | — | — | ⬜ | *not described yet* |
| 25 | [`HasAmplitudeBlocks.hilbertSchmidtNorm_sum_smul_sub_besselTranslate_sq_le`](25-HasAmplitudeBlocks.hilbertSchmidtNorm_sum_smul_sub_besselTra.md) | lemma | 617–703 | — | — | ⬜ | *not described yet* |
| 26 | [`sum_norm_sq_coeff_of_isCentralProj`](26-sum_norm_sq_coeff_of_isCentralProj.md) | lemma | 706–727 | — | — | ⬜ | *not described yet* |
| 27 | [`mem_besselU_of_reduction_eq_one`](27-mem_besselU_of_reduction_eq_one.md) | lemma | 730–763 | — | — | ⬜ | *not described yet* |
| 28 | [Short definitions: `reducedChar`, `reducedCharMean`](28-reducedChar-and-1-more.md) | definitions | 766–780 | — | — | ⬜ | *not described yet* |
| 29 | [`reducedCharMean_conj`](29-reducedCharMean_conj.md) | lemma | 783–787 | — | — | ⬜ | *not described yet* |
| 30 | [`trace_besselTranslate_eq_mul_reducedChar`](30-trace_besselTranslate_eq_mul_reducedChar.md) | lemma | 790–819 | — | — | ⬜ | *not described yet* |
| 31 | [`extendedBesselChar_toPlaces_eq_reducedChar`](31-extendedBesselChar_toPlaces_eq_reducedChar.md) | lemma | 822–868 | — | — | ⬜ | *not described yet* |
| 32 | [`integral_extendedBesselChar_conj_eq`](32-integral_extendedBesselChar_conj_eq.md) | lemma | 871–932 | — | — | ⬜ | *not described yet* |
| 33 | [`sum_sq_norm_integral_extendedBesselChar_conjugate_le`](33-sum_sq_norm_integral_extendedBesselChar_conjugate_le.md) | lemma | 935–1012 | — | — | ⬜ | *not described yet* |
| 34 | [`inv_ideleM_mem_integralOff`](34-inv_ideleM_mem_integralOff.md) | lemma | 1015–1034 | — | — | ⬜ | *not described yet* |
| 35 | [`sum_norm_reducedCharMean_sq_le`](35-sum_norm_reducedCharMean_sq_le.md) | theorem | 1037–1077 | — | — | ⬜ | *not described yet* |
| 36 | [`re_sum_coeff_mul_trace_besselTranslate_le`](36-re_sum_coeff_mul_trace_besselTranslate_le.md) | lemma | 1080–1134 | — | — | ⬜ | *not described yet* |
| 37 | [`HasAmplitudeBlocks.hilbertSchmidtNorm_asAlgebraHom_comp_sq_le`](37-HasAmplitudeBlocks.hilbertSchmidtNorm_asAlgebraHom_comp_sq_l.md) | lemma | 1137–1220 | — | — | ⬜ | *not described yet* |
| 38 | [`finrank_source_eq_sourceDim`](38-finrank_source_eq_sourceDim.md) | lemma | 1223–1230 | — | — | ⬜ | *not described yet* |
| 39 | [`HasAmplitudeBlocks.hilbertSchmidtNorm_one_sub_piTensorElem_comp_sq_le`](39-HasAmplitudeBlocks.hilbertSchmidtNorm_one_sub_piTensorElem_c.md) | theorem | 1233–1274 | — | — | ⬜ | *not described yet* |
| 40 | [`HasAmplitudeBlocks.isNearIsometry_piTensorElem_comp`](40-HasAmplitudeBlocks.isNearIsometry_piTensorElem_comp.md) | theorem | 1277–1319 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/SecondMoment/FewTranslates.lean`](../../SecondMoment/FewTranslates.lean/README.md) · [`src/New/Spanning/Unfolding/MomentBounds.lean`](../MomentBounds.lean/README.md)

**Used by files:** [`src/New/Spanning/SecondMoment/SpanningTheorem.lean`](../../SecondMoment/SpanningTheorem.lean/README.md)
<!-- /frag:index -->
