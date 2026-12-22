<!-- frag:readme file src/Lib/Shimura/GoodReduction/GaussSums.lean -->
# `src/Lib/Shimura/GoodReduction/GaussSums.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 518 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [GaussSums.lean](../../../../../../src/Lib/Shimura/GoodReduction/GaussSums.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`IsHermitianAction`](02-IsHermitianAction.md) | structure | 58–75 | — | — | ⬜ | *not described yet* |
| 3 | [`instance : NeZero (star a)`](03-instance-NeZero-star-a.md) | instance | 78–81 | — | — | ⬜ | *not described yet* |
| 4 | [`action_comm`](04-action_comm.md) | lemma | 84–87 | — | — | ⬜ | *not described yet* |
| 5 | [`action_injective`](05-action_injective.md) | lemma | 90–102 | — | — | ⬜ | *not described yet* |
| 6 | [`action_isInvertible`](06-action_isInvertible.md) | lemma | 105–109 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `multiplier`, `normShift`, `divLattice`, `MulKernel`](07-multiplier-and-3-more.md) | definitions | 112–137 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `map_divLattice_mem`, `out_mem_iff_eq_zero`, `riemannForm_apply_beta_eq_sub`, `isAppellHumbert`](08-map_divLattice_mem-and-3-more.md) | theorems | 140–169 | — | — | ⬜ | *not described yet* |
| 9 | [`riemannPhase_eq_one`](09-riemannPhase_eq_one.md) | lemma | 172–180 | — | — | ⬜ | *not described yet* |
| 10 | [`normShift_normShift_of_mem`](10-normShift_normShift_of_mem.md) | lemma | 183–188 | — | — | ⬜ | *not described yet* |
| 11 | [`normShift_map_out`](11-normShift_map_out.md) | lemma | 191–203 | — | — | ⬜ | *not described yet* |
| 12 | [`multiplier_eq_exp`](12-multiplier_eq_exp.md) | lemma | 206–210 | — | — | ⬜ | *not described yet* |
| 13 | [`nsmul`](13-nsmul.md) | lemma | 213–226 | — | — | ⬜ | *not described yet* |
| 14 | [`card_mulKernel`](14-card_mulKernel.md) | lemma | 229–238 | — | — | ⬜ | *not described yet* |
| 15 | [`instance : Fintype (h.MulKernel a)`](15-instance-Fintype-h.MulKernel-a.md) | instance | 241–244 | — | — | ⬜ | *not described yet* |
| 16 | [`normShift_sum_eq_char_smul`](16-normShift_sum_eq_char_smul.md) | lemma | 247–274 | — | — | ⬜ | *not described yet* |
| 17 | [`sum_conj_pow_four_eq_sum_pow_four`](17-sum_conj_pow_four_eq_sum_pow_four.md) | lemma | 277–332 | — | — | ⬜ | *not described yet* |
| 18 | [`exp_eq_of_mem_lattice`](18-exp_eq_of_mem_lattice.md) | lemma | 335–342 | — | — | ⬜ | *not described yet* |
| 19 | [`poincareSeries_add`](19-poincareSeries_add.md) | lemma | 345–362 | — | — | ⬜ | *not described yet* |
| 20 | [`isContPeriodic_poincareSeries`](20-isContPeriodic_poincareSeries.md) | lemma | 365–377 | — | — | ⬜ | *not described yet* |
| 21 | [`exp_mul_sub_eq_of_sub_mem`](21-exp_mul_sub_eq_of_sub_mem.md) | lemma | 380–390 | — | — | ⬜ | *not described yet* |
| 22 | [`hasSum_poincareSeries_mulKernel`](22-hasSum_poincareSeries_mulKernel.md) | lemma | 393–431 | — | — | ⬜ | *not described yet* |
| 23 | [`isSelfAdjoint_quotMean_pow`](23-isSelfAdjoint_quotMean_pow.md) | lemma | 434–518 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/GoodReduction/TorsionSizes.lean`](../TorsionSizes.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../Uniformisation/HolomorphicFamilies.lean/README.md)

**Used by files:** [`src/Lib/Shimura/GoodReduction/MultiplicativeNorm.lean`](../MultiplicativeNorm.lean/README.md)
<!-- /frag:index -->
