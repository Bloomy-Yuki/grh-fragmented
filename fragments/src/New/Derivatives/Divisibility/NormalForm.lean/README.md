<!-- frag:readme file src/New/Derivatives/Divisibility/NormalForm.lean -->
# `src/New/Derivatives/Divisibility/NormalForm.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 462 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [NormalForm.lean](../../../../../../src/New/Derivatives/Divisibility/NormalForm.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–36 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `coupling`, `couplingSum`, `HasNormalForm`](02-coupling-and-2-more.md) | definitions | 39–59 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `subst_expSubst`, `subst_coupling`, `rescale_coupling`](03-subst_expSubst-and-2-more.md) | theorems | 62–85 | — | — | ⬜ | *not described yet* |
| 4 | [`le_order_coupling`](04-le_order_coupling.md) | lemma | 88–95 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `hasSum_couplingSum`, `constantCoeff_couplingSum`](05-hasSum_couplingSum-and-1-more.md) | theorems | 98–111 | — | — | ⬜ | *not described yet* |
| 6 | [`hasSum_subst_couplingSum`](06-hasSum_subst_couplingSum.md) | lemma | 114–124 | — | — | ⬜ | *not described yet* |
| 7 | [`rescale_couplingSum`](07-rescale_couplingSum.md) | lemma | 127–140 | — | — | ⬜ | *not described yet* |
| 8 | [`norm_coeff_expSubst_smul_le_one`](08-norm_coeff_expSubst_smul_le_one.md) | lemma | 143–153 | — | — | ⬜ | *not described yet* |
| 9 | [`HasNormalForm.of_dvd_sub`](09-HasNormalForm.of_dvd_sub.md) | lemma | 156–181 | — | — | ⬜ | *not described yet* |
| 10 | [`HasNormalForm.exists_subst_eq_mul_expSubst`](10-HasNormalForm.exists_subst_eq_mul_expSubst.md) | lemma | 184–203 | — | — | ⬜ | *not described yet* |
| 11 | [`HasNormalForm.rescale`](11-HasNormalForm.rescale.md) | lemma | 206–221 | — | — | ⬜ | *not described yet* |
| 12 | [`HasNormalForm.exists_of_norm_eq`](12-HasNormalForm.exists_of_norm_eq.md) | lemma | 224–246 | — | — | ⬜ | *not described yet* |
| 13 | [`le_order_subst_coupling_pow`](13-le_order_subst_coupling_pow.md) | lemma | 249–260 | — | — | ⬜ | *not described yet* |
| 14 | [`dvd_coeff_subst_couplingSum`](14-dvd_coeff_subst_couplingSum.md) | lemma | 263–282 | — | — | ⬜ | *not described yet* |
| 15 | [`HasNormalForm.norm_coeff_subst_le_one`](15-HasNormalForm.norm_coeff_subst_le_one.md) | lemma | 285–312 | — | — | ⬜ | *not described yet* |
| 16 | [`partnerPowerSum`](16-partnerPowerSum.md) | def | 315–322 | — | — | ⬜ | *not described yet* |
| 17 | [`dvd_pderiv_pow_pow`](17-dvd_pderiv_pow_pow.md) | lemma | 325–329 | — | — | ⬜ | *not described yet* |
| 18 | [`dvd_pderiv_coupling_sub`](18-dvd_pderiv_coupling_sub.md) | lemma | 332–346 | — | — | ⬜ | *not described yet* |
| 19 | [`coeff_partnerPowerSum_self`](19-coeff_partnerPowerSum_self.md) | lemma | 349–355 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_single_of_coeff_partnerPowerSum_ne_zero`](20-exists_single_of_coeff_partnerPowerSum_ne_zero.md) | lemma | 358–366 | — | — | ⬜ | *not described yet* |
| 21 | [`le_order_partnerPowerSum`](21-le_order_partnerPowerSum.md) | lemma | 369–374 | — | — | ⬜ | *not described yet* |
| 22 | [`summable_smul_partnerPowerSum`](22-summable_smul_partnerPowerSum.md) | lemma | 377–386 | — | — | ⬜ | *not described yet* |
| 23 | [`dvd_pderiv_couplingSum_sub`](23-dvd_pderiv_couplingSum_sub.md) | lemma | 389–411 | — | — | ⬜ | *not described yet* |
| 24 | [`residue_coeff_pderiv_couplingSum_eq`](24-residue_coeff_pderiv_couplingSum_eq.md) | lemma | 414–429 | — | — | ⬜ | *not described yet* |
| 25 | [`residue_coeff_pderiv_couplingSum`](25-residue_coeff_pderiv_couplingSum.md) | lemma | 432–448 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_eq_single_of_residue_coeff_pderiv_ne_zero`](26-exists_eq_single_of_residue_coeff_pderiv_ne_zero.md) | lemma | 451–462 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/SeriesBounds.lean`](../../../../Lib/General/Algebra/SeriesBounds.lean/README.md) · [`src/Lib/General/Algebra/SeriesCongruences.lean`](../../../../Lib/General/Algebra/SeriesCongruences.lean/README.md) · [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../../../Lib/General/NumberTheory/PadicLimitsValuation.lean/README.md)

**Used by files:** [`src/New/Derivatives/FormalGroup/ThetaProducts.lean`](../../FormalGroup/ThetaProducts.lean/README.md)
<!-- /frag:index -->
