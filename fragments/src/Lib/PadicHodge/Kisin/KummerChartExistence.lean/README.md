<!-- frag:readme file src/Lib/PadicHodge/Kisin/KummerChartExistence.lean -->
# `src/Lib/PadicHodge/Kisin/KummerChartExistence.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 495 · **Fragments:** 18 · **Reviewed:** 0/18 · **Source:** [KummerChartExistence.lean](../../../../../../src/Lib/PadicHodge/Kisin/KummerChartExistence.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`wittToQpBar`](02-wittToQpBar.md) | def | 51–54 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `coe_wittToQpBar`, `wittToQpBar_injective`](03-coe_wittToQpBar-and-1-more.md) | theorems | 57–65 | — | — | ⬜ | *not described yet* |
| 4 | [`smul_algebraMap_wittFq_eq_iff`](04-smul_algebraMap_wittFq_eq_iff.md) | lemma | 68–86 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `FrobGroup`, `FrobGroup.snd`, `FrobGroup.φ`, `FrobGroup.inr`, `instance : MulSemiringAction (FrobGroup Γ) OFlat`](05-FrobGroup-and-4-more.md) | definitions | 89–121 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `phi_smul_oFlat`, `phi_smul_ainf`, `phi_smul_wittCFlat`, `FrobGroup.phi_pow_smul`, `isUnit_teichmuller_sub`](06-phi_smul_oFlat-and-4-more.md) | theorems | 124–155 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : HasEnoughRootsOfUnity (flatFq f) (p ^ f.val - 1)`](07-instance-HasEnoughRootsOfUnity-flatFq-f-p-f.val-1.md) | instance | 158–159 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_flatFq_teichmuller_eq`](08-exists_flatFq_teichmuller_eq.md) | lemma | 162–178 | — | — | ⬜ | *not described yet* |
| 9 | [`fixes_roots_iff_fixesLambda`](09-fixes_roots_iff_fixesLambda.md) | lemma | 181–205 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_smul_teichmuller_eq`](10-exists_smul_teichmuller_eq.md) | lemma | 208–281 | — | — | ⬜ | *not described yet* |
| 11 | [`KummerChart`](11-KummerChart.md) | class | 284–302 | — | — | ⬜ | *not described yet* |
| 12 | [`KummerChart.thetaPhiInv_phi_pow`](12-KummerChart.thetaPhiInv_phi_pow.md) | lemma | 305–311 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `KummerChart.differentBound`, `KummerChart.IsUnramified`](13-KummerChart.differentBound-and-1-more.md) | definitions | 314–323 | — | — | ⬜ | *not described yet* |
| 14 | [`KummerChart.chart_isChartOf`](14-KummerChart.chart_isChartOf.md) | lemma | 326–331 | — | — | ⬜ | *not described yet* |
| 15 | [`Chart.exists_smul_z_eq_of_transitive`](15-Chart.exists_smul_z_eq_of_transitive.md) | lemma | 334–346 | — | — | ⬜ | *not described yet* |
| 16 | [`associated_pow_neg_of_irreducible`](16-associated_pow_neg_of_irreducible.md) | lemma | 349–367 | — | — | ⬜ | *not described yet* |
| 17 | [`KummerChart.IsChartFor`](17-KummerChart.IsChartFor.md) | structure | 370–382 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_kummerChart`](18-exists_kummerChart.md) | lemma | 385–495 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Crystalline/HodgeTateForms.lean`](../../Crystalline/HodgeTateForms.lean/README.md) · [`src/Lib/PadicHodge/Kisin/Charts.lean`](../Charts.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/ArtinSchreierSequence.lean`](../../ArtinSchreierSequence.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/FixedRatios.lean`](../../Crystalline/FixedRatios.lean/README.md)
<!-- /frag:index -->
