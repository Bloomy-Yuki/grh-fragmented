<!-- frag:readme file src/New/UpperBound/Kernels/ThetaLiftGauge.lean -->
# `src/New/UpperBound/Kernels/ThetaLiftGauge.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 596 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [ThetaLiftGauge.lean](../../../../../../src/New/UpperBound/Kernels/ThetaLiftGauge.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`New.weylGauge_add_le_max`](02-New.weylGauge_add_le_max.md) | lemma | 66–70 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Kernel.raises`](03-New.Kernel.raises.md) | def | 73–84 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Kernel.smul_mem_raises`](04-New.Kernel.smul_mem_raises.md) | lemma | 87–106 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Kernel.omega_mem_raises_iff`](05-New.Kernel.omega_mem_raises_iff.md) | lemma | 109–122 | — | — | ⬜ | *not described yet* |
| 6 | [`New.diagonalWeight`](06-New.diagonalWeight.md) | def | 125–133 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `New.diagonalWeight_nonneg`, `New.diagonalWeight_one`](07-New.diagonalWeight_nonneg-and-1-more.md) | theorems | 136–147 | — | — | ⬜ | *not described yet* |
| 8 | [`pairWeil_mem_standardData`](08-pairWeil_mem_standardData.md) | lemma | 150–182 | — | — | ⬜ | *not described yet* |
| 9 | [`omega_mem_raises_of_schurJet_le`](09-omega_mem_raises_of_schurJet_le.md) | lemma | 185–257 | — | — | ⬜ | *not described yet* |
| 10 | [`omega_mem_raises_of_jet_minorProd_le`](10-omega_mem_raises_of_jet_minorProd_le.md) | lemma | 260–302 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_raises_of_standardData`](11-mem_raises_of_standardData.md) | lemma | 305–343 | — | — | ⬜ | *not described yet* |
| 12 | [`mem_raises_predictedDivisibility`](12-mem_raises_predictedDivisibility.md) | lemma | 346–374 | — | — | ⬜ | *not described yet* |
| 13 | [`smul_mem_raises_of_dvd`](13-smul_mem_raises_of_dvd.md) | lemma | 377–404 | — | — | ⬜ | *not described yet* |
| 14 | [`absNorm_span_natCast_eq_pow_numInfPlaces`](14-absNorm_span_natCast_eq_pow_numInfPlaces.md) | lemma | 407–422 | — | — | ⬜ | *not described yet* |
| 15 | [`_root_.New.Modulus.card_residueRing_le`](15-_root_.New.Modulus.card_residueRing_le.md) | lemma | 425–434 | — | — | ⬜ | *not described yet* |
| 16 | [`smul_schrodingerOp_mem_standardData`](16-smul_schrodingerOp_mem_standardData.md) | lemma | 437–472 | — | — | ⬜ | *not described yet* |
| 17 | [`vacuumScale_pow_smul_vacuumDatum`](17-vacuumScale_pow_smul_vacuumDatum.md) | lemma | 475–484 | — | — | ⬜ | *not described yet* |
| 18 | [`smul_vacuumDatum_mem_standardData`](18-smul_vacuumDatum_mem_standardData.md) | lemma | 487–501 | — | — | ⬜ | *not described yet* |
| 19 | [`isAdmissibleCombination_vacuumDatum_of_sum_le`](19-isAdmissibleCombination_vacuumDatum_of_sum_le.md) | lemma | 504–538 | — | — | ⬜ | *not described yet* |
| 20 | [`isAdmissibleCombination_vacuumDatum`](20-isAdmissibleCombination_vacuumDatum.md) | lemma | 541–557 | — | — | ⬜ | *not described yet* |
| 21 | [`isVacuumCombination_vacuumDatum`](21-isVacuumCombination_vacuumDatum.md) | lemma | 560–571 | — | — | ⬜ | *not described yet* |
| 22 | [`isAdmissibleCombination_vacuumDatum_indicator`](22-isAdmissibleCombination_vacuumDatum_indicator.md) | lemma | 574–596 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/KernelLaws.lean`](../../../../Lib/Weil/DualPair/KernelLaws.lean/README.md) · [`src/New/Derivatives/Vacuum/Divisibility.lean`](../../../Derivatives/Vacuum/Divisibility.lean/README.md) · [`src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean`](../JetConjugatesAndBounds.lean/README.md)

**Used by files:** [`src/New/UpperBound/Divisibility/ChainValuation.lean`](../../Divisibility/ChainValuation.lean/README.md) · [`src/New/UpperBound/Kernels/DefiniteKernelSize.lean`](../DefiniteKernelSize.lean/README.md)
<!-- /frag:index -->
