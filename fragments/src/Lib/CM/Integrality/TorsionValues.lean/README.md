<!-- frag:readme file src/Lib/CM/Integrality/TorsionValues.lean -->
# `src/Lib/CM/Integrality/TorsionValues.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 489 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [TorsionValues.lean](../../../../../../src/Lib/CM/Integrality/TorsionValues.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`mem_valRingCp_iff_norm_le_one`](02-mem_valRingCp_iff_norm_le_one.md) | lemma | 52–52 | — | — | ⬜ | *not described yet* |
| 3 | [`norm_le_one_of_sq_add_mul_eq`](03-norm_le_one_of_sq_add_mul_eq.md) | lemma | 55–66 | — | — | ⬜ | *not described yet* |
| 4 | [`norm_a₁_le_one`](04-norm_a1_le_one.md) | lemma | 69–78 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `IsTorsion`, `torsionValue`](05-IsTorsion-and-1-more.md) | definitions | 81–103 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IsTorsion.of_mem`, `IsTorsion.natCast_mul`, `IsTorsion.neg`](06-IsTorsion.of_mem-and-2-more.md) | theorems | 106–118 | — | — | ⬜ | *not described yet* |
| 7 | [`IsTorsion.add`](07-IsTorsion.add.md) | lemma | 121–132 | — | — | ⬜ | *not described yet* |
| 8 | [`IsTorsion.mul_of_isogeny`](08-IsTorsion.mul_of_isogeny.md) | lemma | 135–140 | — | — | ⬜ | *not described yet* |
| 9 | [`torsionValue_eq`](09-torsionValue_eq.md) | lemma | 143–151 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `torsionValue_mul`, `torsionValue_pow`, `torsionValue_eq_mul_theta_pow`, `torsionValue_comp_isogeny`](10-torsionValue_mul-and-3-more.md) | theorems | 154–180 | — | — | ⬜ | *not described yet* |
| 11 | [`pi_mul_I_mul_riemannForm_eq`](11-pi_mul_I_mul_riemannForm_eq.md) | lemma | 183–192 | — | — | ⬜ | *not described yet* |
| 12 | [`torsionValue_twistedTranslate`](12-torsionValue_twistedTranslate.md) | lemma | 195–205 | — | — | ⬜ | *not described yet* |
| 13 | [`norm_torsionValue_twistedTranslate`](13-norm_torsionValue_twistedTranslate.md) | lemma | 208–225 | — | — | ⬜ | *not described yet* |
| 14 | [`HasIntegralValues`](14-HasIntegralValues.md) | def | 228–231 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `HasIntegralValues.mul`, `HasIntegralValues.pow`, `HasIntegralValues.comp_isogeny`](15-HasIntegralValues.mul-and-2-more.md) | theorems | 234–261 | — | — | ⬜ | *not described yet* |
| 16 | [`HasIntegralValues.translate`](16-HasIntegralValues.translate.md) | lemma | 264–273 | — | — | ⬜ | *not described yet* |
| 17 | [`squarePair`](17-squarePair.md) | def | 275–277 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `squarePair_fst_eq_zero_iff`, `squarePair_snd_eq_zero_iff`, `squarePair_ne_zero`](18-squarePair_fst_eq_zero_iff-and-2-more.md) | theorems | 280–294 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_squarePair_add_of_mem`](19-norm_squarePair_add_of_mem.md) | lemma | 297–316 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `torsionValue_two_mul`, `torsionValue_theta_two_mul`](20-torsionValue_two_mul-and-1-more.md) | theorems | 319–332 | — | — | ⬜ | *not described yet* |
| 21 | [`torsionValue_sigma_two_mul_sq`](21-torsionValue_sigma_two_mul_sq.md) | lemma | 335–345 | — | — | ⬜ | *not described yet* |
| 22 | [`squarePair_two_mul`](22-squarePair_two_mul.md) | lemma | 348–356 | — | — | ⬜ | *not described yet* |
| 23 | [`squarePair_two_pow_mul`](23-squarePair_two_pow_mul.md) | lemma | 359–366 | — | — | ⬜ | *not described yet* |
| 24 | [`norm_squarePair_two_pow_mul`](24-norm_squarePair_two_pow_mul.md) | lemma | 369–377 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_ne_two_pow_modEq`](25-exists_ne_two_pow_modEq.md) | lemma | 380–386 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_squarePair`](26-norm_squarePair.md) | lemma | 389–409 | — | — | ⬜ | *not described yet* |
| 27 | [`max_norm_torsionValue`](27-max_norm_torsionValue.md) | lemma | 412–423 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `hasIntegralValues_sigma`, `hasIntegralValues_theta`](28-hasIntegralValues_sigma-and-1-more.md) | theorems | 426–439 | — | — | ⬜ | *not described yet* |
| 29 | [`torsionValue_translatedYThetaCube_sq_add`](29-torsionValue_translatedYThetaCube_sq_add.md) | lemma | 442–450 | — | — | ⬜ | *not described yet* |
| 30 | [`hasIntegralValues_translatedYThetaCube`](30-hasIntegralValues_translatedYThetaCube.md) | lemma | 453–472 | — | — | ⬜ | *not described yet* |
| 31 | [`hasIntegralValues_monomialSection`](31-hasIntegralValues_monomialSection.md) | lemma | 475–489 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/GoodReduction.lean`](../../GoodReduction.lean/README.md) · [`src/Lib/CM/Integrality/Doubling.lean`](../Doubling.lean/README.md)

**Used by files:** [`src/Lib/CM/FormalGroup/IntegralParameter.lean`](../../FormalGroup/IntegralParameter.lean/README.md)
<!-- /frag:index -->
