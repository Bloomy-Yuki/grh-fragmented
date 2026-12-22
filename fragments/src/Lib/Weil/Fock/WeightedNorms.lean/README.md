<!-- frag:readme file src/Lib/Weil/Fock/WeightedNorms.lean -->
# `src/Lib/Weil/Fock/WeightedNorms.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 650 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [WeightedNorms.lean](../../../../../../src/Lib/Weil/Fock/WeightedNorms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`fockMoment`](02-fockMoment.md) | def | 62–67 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `integrable_fockVector`, `enorm_eq_lintegral_enorm`, `fockMoment_zero`, `fockMoment_smul`, `fockMoment_eq`](03-integrable_fockVector-and-4-more.md) | theorems | 70–92 | — | — | ⬜ | *not described yet* |
| 4 | [`fockMoment_realHeisenbergOp_le`](04-fockMoment_realHeisenbergOp_le.md) | lemma | 95–114 | — | — | ⬜ | *not described yet* |
| 5 | [`_root_.New.Exchange.IsSchwartzVector`](05-_root_.New.Exchange.IsSchwartzVector.md) | def | 117–118 | — | — | ⬜ | *not described yet* |
| 6 | [`enorm_le_mul_fockMoment`](06-enorm_le_mul_fockMoment.md) | lemma | 121–141 | — | — | ⬜ | *not described yet* |
| 7 | [`fockMoment_polyVector_ne_top`](07-fockMoment_polyVector_ne_top.md) | lemma | 144–167 | — | — | ⬜ | *not described yet* |
| 8 | [`isSchwartzVector_vacVector`](08-isSchwartzVector_vacVector.md) | lemma | 170–171 | — | — | ⬜ | *not described yet* |
| 9 | [`fockMoment_integral_le`](09-fockMoment_integral_le.md) | lemma | 174–202 | — | — | ⬜ | *not described yet* |
| 10 | [`isSchwartzVector_integral`](10-isSchwartzVector_integral.md) | lemma | 205–213 | — | — | ⬜ | *not described yet* |
| 11 | [`lintegral_fockMoment_smul_le`](11-lintegral_fockMoment_smul_le.md) | lemma | 216–230 | — | — | ⬜ | *not described yet* |
| 12 | [`pow_mul_realVac_le`](12-pow_mul_realVac_le.md) | lemma | 233–246 | — | — | ⬜ | *not described yet* |
| 13 | [`pow_mul_realVac_mul_realVac_mul_exp_le`](13-pow_mul_realVac_mul_realVac_mul_exp_le.md) | lemma | 249–281 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `prodX`, `partialKernelOp`](14-prodX-and-1-more.md) | definitions | 284–294 | — | — | ⬜ | *not described yet* |
| 15 | [`smul_one_sub_partialKernelOp_apply`](15-smul_one_sub_partialKernelOp_apply.md) | lemma | 297–340 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_smul_mul_sum_le`](16-norm_smul_mul_sum_le.md) | lemma | 343–364 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_tendsto_fockMoment`](17-exists_tendsto_fockMoment.md) | lemma | 367–430 | — | — | ⬜ | *not described yet* |
| 18 | [`one_add_enorm_mulVec_le`](18-one_add_enorm_mulVec_le.md) | lemma | 433–441 | — | — | ⬜ | *not described yet* |
| 19 | [`realWeil_eq_integral`](19-realWeil_eq_integral.md) | lemma | 444–451 | — | — | ⬜ | *not described yet* |
| 20 | [`fockMoment_realWeil_le`](20-fockMoment_realWeil_le.md) | lemma | 454–485 | — | — | ⬜ | *not described yet* |
| 21 | [`New.Fock.hasDerivAt_realHeisenbergOp_realHeisenbergOp`](21-New.Fock.hasDerivAt_realHeisenbergOp_realHeisenbergOp.md) | lemma | 488–540 | — | — | ⬜ | *not described yet* |
| 22 | [`New.Fock.exists_norm_realHeisenbergOp_polyVector_le`](22-New.Fock.exists_norm_realHeisenbergOp_polyVector_le.md) | lemma | 543–615 | — | — | ⬜ | *not described yet* |
| 23 | [`New.Fock.exists_enorm_le_mul_fockMoment_of_norm_sub_le`](23-New.Fock.exists_enorm_le_mul_fockMoment_of_norm_sub_le.md) | lemma | 618–650 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Fock/Basic.lean`](../Basic.lean/README.md)

**Used by files:** [`src/Lib/Weil/Fock/PolynomialVectors.lean`](../PolynomialVectors.lean/README.md) · [`src/Lib/Weil/MixedModel/FockSections.lean`](../../MixedModel/FockSections.lean/README.md)
<!-- /frag:index -->
