<!-- frag:readme file src/Lib/Weil/Construction/ThetaJets.lean -->
# `src/Lib/Weil/Construction/ThetaJets.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 318 · **Fragments:** 14 · **Reviewed:** 0/14 · **Source:** [ThetaJets.lean](../../../../../../src/Lib/Weil/Construction/ThetaJets.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `Space.IsStd`, `instance : (stdSpace E n).IsStd`, `instance : ((stdSpace E n).hom (stdSpace E n')).IsStd`, `Space.jetSeries`](02-Space.IsStd-and-3-more.md) | definitions | 69–99 | — | — | ⬜ | *not described yet* |
| 3 | [`Space.jet_jetSeries_eq_theta`](03-Space.jet_jetSeries_eq_theta.md) | lemma | 102–120 | — | — | ⬜ | *not described yet* |
| 4 | [`boxes`](04-boxes.md) | abbrev | 123–126 | — | — | ⬜ | *not described yet* |
| 5 | [`schurJet`](05-schurJet.md) | def | 129–138 | — | — | ⬜ | *not described yet* |
| 6 | [`IsJetConjugate`](06-IsJetConjugate.md) | abbrev | 141–153 | — | — | ⬜ | *not described yet* |
| 7 | [`constantCoeff_jetSeries`](07-constantCoeff_jetSeries.md) | lemma | 156–164 | — | — | ⬜ | *not described yet* |
| 8 | [`realImage`](08-realImage.md) | def | 167–185 | — | — | ⬜ | *not described yet* |
| 9 | [`denseRange_finiteImage`](09-denseRange_finiteImage.md) | lemma | 188–191 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_finiteImage_approx`](10-exists_finiteImage_approx.md) | lemma | 194–207 | — | — | ⬜ | *not described yet* |
| 11 | [`vecAtPoint_eq_adelicSum`](11-vecAtPoint_eq_adelicSum.md) | lemma | 210–217 | — | — | ⬜ | *not described yet* |
| 12 | [`entireTheta_translate_finiteImage`](12-entireTheta_translate_finiteImage.md) | lemma | 220–254 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `realImage_smul_apply`, `finiteImage_smul_apply`](13-realImage_smul_apply-and-1-more.md) | theorems | 257–268 | — | — | ⬜ | *not described yet* |
| 14 | [`semichar_finiteImage`](14-semichar_finiteImage.md) | lemma | 271–318 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/PolarDecomposition.lean`](../../../General/LinearAlgebra/PolarDecomposition.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/DimensionFormula.lean`](../../../Shimura/ComplexTheta/DimensionFormula.lean/README.md) · [`src/Lib/Weil/DualPair/Defs.lean`](../../DualPair/Defs.lean/README.md) · [`src/Lib/Weil/MixedModel/RealTheta.lean`](../../MixedModel/RealTheta.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/SmoothAlgebraicForms.lean`](../../../Adelic/AutomorphicForms/SmoothAlgebraicForms.lean/README.md) · [`src/Lib/Weil/Construction/ThetaDictionary.lean`](../ThetaDictionary.lean/README.md) · [`src/New/Derivatives/FormalGroup/Resolution.lean`](../../../../New/Derivatives/FormalGroup/Resolution.lean/README.md)
<!-- /frag:index -->
