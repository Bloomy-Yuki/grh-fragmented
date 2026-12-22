<!-- frag:readme file src/Lib/Adelic/QuotientMeasure/Basic.lean -->
# `src/Lib/Adelic/QuotientMeasure/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 955 · **Fragments:** 42 · **Reviewed:** 0/42 · **Source:** [Basic.lean](../../../../../../src/Lib/Adelic/QuotientMeasure/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `Subgroup.IsCocompact`, `Subgroup.FixesLeft`, `IsCutoff`, `chosenCutoff`, `orbitMeasure`, `HasCutoff`](02-Subgroup.IsCocompact-and-5-more.md) | definitions | 58–95 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `isCutoff_chosenCutoff`, `measurable_chosenCutoff`, `lintegral_chosenCutoff_smul`](03-isCutoff_chosenCutoff-and-2-more.md) | theorems | 98–115 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `mulActionSubgroupSelf`, `smulSubgroupSelf`](04-mulActionSubgroupSelf-and-1-more.md) | definitions | 118–125 | — | — | ⬜ | *not described yet* |
| 5 | [`_root_.Subgroup.quotMeasure`](05-_root_.Subgroup.quotMeasure.md) | abbrev | 128–138 | — | — | ⬜ | *not described yet* |
| 6 | [`identDistrib_orbitMeasure_of_unfold`](06-identDistrib_orbitMeasure_of_unfold.md) | lemma | 141–190 | — | — | ⬜ | *not described yet* |
| 7 | [`instance {S : Subgroup H} : MeasurableSMul₂ S X`](07-instance-S-Subgroup-H-MeasurableSMul2-S-X.md) | instance | 193–198 | — | — | ⬜ | *not described yet* |
| 8 | [`measurePreserving_smul_prod`](08-measurePreserving_smul_prod.md) | lemma | 201–222 | — | — | ⬜ | *not described yet* |
| 9 | [`IsCutoff.measurePreserving`](09-IsCutoff.measurePreserving.md) | lemma | 225–233 | — | — | ⬜ | *not described yet* |
| 10 | [`identDistrib_orbitMeasure`](10-identDistrib_orbitMeasure.md) | lemma | 236–245 | — | — | ⬜ | *not described yet* |
| 11 | [`IsCutoff.ae_cutoff_lt_top`](11-IsCutoff.ae_cutoff_lt_top.md) | lemma | 248–260 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `IsCutoff.integral_orbitMeasure`, `measurePreserving_orbitMeasure`](12-IsCutoff.integral_orbitMeasure-and-1-more.md) | theorems | 263–286 | — | — | ⬜ | *not described yet* |
| 13 | [`dense_of_ae_orbitMeasure`](13-dense_of_ae_orbitMeasure.md) | lemma | 289–304 | — | — | ⬜ | *not described yet* |
| 14 | [`lintegral_orbitMeasure_lintegral`](14-lintegral_orbitMeasure_lintegral.md) | lemma | 307–322 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `measurePreserving_count`, `integral_count_eq_tsum`](15-measurePreserving_count-and-1-more.md) | theorems | 325–352 | — | — | ⬜ | *not described yet* |
| 16 | [`tsum_toReal_smul_of_tsum_eq_one`](16-tsum_toReal_smul_of_tsum_eq_one.md) | lemma | 355–363 | — | — | ⬜ | *not described yet* |
| 17 | [`hasCutoff_of_proper`](17-hasCutoff_of_proper.md) | instance | 366–416 | — | — | ⬜ | *not described yet* |
| 18 | [`instance [DiscreteTopology H] : IsHaarMeasure (count (α`](18-instance-DiscreteTopology-H-IsHaarMeasure-count.md) | instance | 419–425 | — | — | ⬜ | *not described yet* |
| 19 | [`cosetProdEquiv`](19-cosetProdEquiv.md) | abbrev | 428–439 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `cosetProdEquiv_apply`, `cosetProdEquiv_symm_apply_fst`, `cosetProdEquiv_symm_apply_snd`](20-cosetProdEquiv_apply-and-2-more.md) | theorems | 442–458 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `instance : DiscreteTopology (Γ.subgroupOf N)`, `instance : DiscreteTopology ↥(Γ ⊓ N)`, `instance : Countable Γ`, `instance : SecondCountableTopology N`, `locallyCompactSpace_of_isClosed`, `hasCutoff_count`](21-instance-DiscreteTopology-.subgroupOf-N-and-5-more.md) | definitions | 461–491 | — | — | ⬜ | *not described yet* |
| 22 | [`quotMeasure_bot`](22-quotMeasure_bot.md) | lemma | 494–503 | — | — | ⬜ | *not described yet* |
| 23 | [`integrable_quotMeasure_tsum`](23-integrable_quotMeasure_tsum.md) | lemma | 506–517 | — | — | ⬜ | *not described yet* |
| 24 | [`integral_quotMeasure_tsum_eq`](24-integral_quotMeasure_tsum_eq.md) | lemma | 520–529 | — | — | ⬜ | *not described yet* |
| 25 | [`integral_quotMeasure_tsum`](25-integral_quotMeasure_tsum.md) | lemma | 532–542 | — | — | ⬜ | *not described yet* |
| 26 | [`New.identDistrib_orbitMeasure_comp`](26-New.identDistrib_orbitMeasure_comp.md) | lemma | 545–583 | — | — | ⬜ | *not described yet* |
| 27 | [`New.identDistrib_orbitMeasure_mul_right`](27-New.identDistrib_orbitMeasure_mul_right.md) | lemma | 586–596 | — | — | ⬜ | *not described yet* |
| 28 | [`instance : NeZero (Γ.quotMeasure μ)`](28-instance-NeZero-.quotMeasure.md) | instance | 599–622 | — | — | ⬜ | *not described yet* |
| 29 | [`isMulRightInvariant_of_finite_covolume`](29-isMulRightInvariant_of_finite_covolume.md) | lemma | 625–650 | — | — | ⬜ | *not described yet* |
| 30 | [`instance [CompactSpace G] : IsMulRightInvariant μ`](30-instance-CompactSpace-G-IsMulRightInvariant.md) | instance | 653–657 | — | — | ⬜ | *not described yet* |
| 31 | [`instance [IsMulRightInvariant μ] : IsInvInvariant μ`](31-instance-IsMulRightInvariant-IsInvInvariant.md) | instance | 660–670 | — | — | ⬜ | *not described yet* |
| 32 | [`isFiniteMeasure_quotMeasure_of_cocompact`](32-isFiniteMeasure_quotMeasure_of_cocompact.md) | lemma | 673–696 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_eq_smul_haar`](33-exists_eq_smul_haar.md) | lemma | 699–724 | — | — | ⬜ | *not described yet* |
| 34 | [Short definitions: `IsContPeriodic`, `IsDualFamily.quotMeasurableSpace`, `instance : BorelSpace (B ⧸ B₀)`, `instance : IsProbabilityMeasure (α`, `quotMean`](34-IsContPeriodic-and-4-more.md) | definitions | 727–770 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `norm_quotMean_le`, `quotMean_const_mul`, `quotMean_const`](35-norm_quotMean_le-and-2-more.md) | theorems | 773–788 | — | — | ⬜ | *not described yet* |
| 36 | [`IsContPeriodic.apply_out_mk`](36-IsContPeriodic.apply_out_mk.md) | lemma | 791–797 | — | — | ⬜ | *not described yet* |
| 37 | [`IsContPeriodic.continuous_out`](37-IsContPeriodic.continuous_out.md) | lemma | 800–807 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `IsContPeriodic.integrable_out`, `quotMean_translate`](38-IsContPeriodic.integrable_out-and-1-more.md) | theorems | 810–823 | — | — | ⬜ | *not described yet* |
| 39 | [`quotMean_quotMean`](39-quotMean_quotMean.md) | lemma | 826–860 | — | — | ⬜ | *not described yet* |
| 40 | [`quotMean_comp`](40-quotMean_comp.md) | lemma | 863–880 | — | — | ⬜ | *not described yet* |
| 41 | [`average_quotMeasure_eq_quotMean`](41-average_quotMeasure_eq_quotMean.md) | lemma | 883–935 | — | — | ⬜ | *not described yet* |
| 42 | [`quotMean_tsum_eq_integral`](42-quotMean_tsum_eq_integral.md) | lemma | 938–955 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Measure/IdempotentKernel.lean`](../../../General/Measure/IdempotentKernel.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Adeles/AdditiveCharacter.lean`](../../Adeles/AdditiveCharacter.lean/README.md) · [`src/Lib/Adelic/Hecke/ClassSums.lean`](../../Hecke/ClassSums.lean/README.md) · [`src/Lib/Adelic/QuotientMeasure/IwasawaUnfolding.lean`](../IwasawaUnfolding.lean/README.md) · [`src/Lib/Adelic/QuotientMeasure/MovingTheQuotient.lean`](../MovingTheQuotient.lean/README.md) · [`src/Lib/Adelic/QuotientMeasure/UnfoldingInStages.lean`](../UnfoldingInStages.lean/README.md) · [`src/Lib/General/Analysis/FourierTransforms.lean`](../../../General/Analysis/FourierTransforms.lean/README.md) · [`src/Lib/General/Measure/IntegralOperators.lean`](../../../General/Measure/IntegralOperators.lean/README.md)
<!-- /frag:index -->
