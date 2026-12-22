<!-- frag:readme file src/Lib/General/Measure/HaarNormalisation.lean -->
# `src/Lib/General/Measure/HaarNormalisation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 244 · **Fragments:** 12 · **Reviewed:** 0/12 · **Source:** [HaarNormalisation.lean](../../../../../../src/Lib/General/Measure/HaarNormalisation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–31 | — | — | ⬜ | *not described yet* |
| 2 | [`New.addHaar_eq_of_integral_eq_one`](02-New.addHaar_eq_of_integral_eq_one.md) | lemma | 34–46 | — | — | ⬜ | *not described yet* |
| 3 | [`setIntegral_add_left_eq_self_of_mem`](03-setIntegral_add_left_eq_self_of_mem.md) | lemma | 49–73 | — | — | ⬜ | *not described yet* |
| 4 | [`setIntegral_char`](04-setIntegral_char.md) | lemma | 76–91 | — | — | ⬜ | *not described yet* |
| 5 | [`setIntegral_eq_finsum`](05-setIntegral_eq_finsum.md) | lemma | 94–128 | — | — | ⬜ | *not described yet* |
| 6 | [`lintegral_ofReal_eq_of_integral_eq`](06-lintegral_ofReal_eq_of_integral_eq.md) | lemma | 131–147 | — | — | ⬜ | *not described yet* |
| 7 | [`lintegral_const_mul_rpow_mul_exp_neg_mul_Ioi`](07-lintegral_const_mul_rpow_mul_exp_neg_mul_Ioi.md) | lemma | 150–158 | — | — | ⬜ | *not described yet* |
| 8 | [`HasGaussianIntegral`](08-HasGaussianIntegral.md) | class | 161–169 | — | — | ⬜ | *not described yet* |
| 9 | [`lintegral_inv_add_rpow`](09-lintegral_inv_add_rpow.md) | lemma | 172–206 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `instance : HasGaussianIntegral (1 / 2) fun x : ℝ ↦ x ^ 2`, `instance : HasGaussianIntegral 1 fun z : ℂ ↦ ‖z‖ ^ 2`](10-instance-HasGaussianIntegral-1-2-fun-x-R-x-2-and-1-more.md) | definitions | 209–216 | — | — | ⬜ | *not described yet* |
| 11 | [`instance [h : HasGaussianIntegral a q] [h' : HasGaussianInt…`](11-instance-h-HasGaussianIntegral-a-q-h-HasGaussianInt.md) | instance | 219–230 | — | — | ⬜ | *not described yet* |
| 12 | [`HasGaussianIntegral.pi`](12-HasGaussianIntegral.pi.md) | instance | 233–244 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Hecke/Basic.lean`](../../../Adelic/Hecke/Basic.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Haar/CayleyChart.lean`](../../../DiscreteSeries/Haar/CayleyChart.lean/README.md) · [`src/Lib/General/Analysis/HolomorphicIntegrals.lean`](../../Analysis/HolomorphicIntegrals.lean/README.md)
<!-- /frag:index -->
