<!-- frag:readme file src/Lib/Weil/Fock/OscillatorPair.lean -->
# `src/Lib/Weil/Fock/OscillatorPair.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 649 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [OscillatorPair.lean](../../../../../../src/Lib/Weil/Fock/OscillatorPair.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [`complexLinearPart`](02-complexLinearPart.md) | def | 72–75 | — | — | ⬜ | *not described yet* |
| 3 | [`complexLinearPart_apply`](03-complexLinearPart_apply.md) | lemma | 78–86 | — | — | ⬜ | *not described yet* |
| 4 | [`det_complexLinearPart`](04-det_complexLinearPart.md) | lemma | 89–103 | — | — | ⬜ | *not described yet* |
| 5 | [`realMultiplier_ne_zero`](05-realMultiplier_ne_zero.md) | lemma | 106–110 | — | — | ⬜ | *not described yet* |
| 6 | [`instance : Invertible (complexLinearPart u)`](06-instance-Invertible-complexLinearPart-u.md) | instance | 113–119 | — | — | ⬜ | *not described yet* |
| 7 | [`harmonic_induction`](07-harmonic_induction.md) | lemma | 122–148 | — | — | ⬜ | *not described yet* |
| 8 | [`fockMatrixCoeff_pderiv`](08-fockMatrixCoeff_pderiv.md) | lemma | 151–192 | — | — | ⬜ | *not described yet* |
| 9 | [`fockMatrixCoeff_X_mul`](09-fockMatrixCoeff_X_mul.md) | lemma | 195–230 | — | — | ⬜ | *not described yet* |
| 10 | [`fockMatrixCoeff_one_left`](10-fockMatrixCoeff_one_left.md) | lemma | 233–267 | — | — | ⬜ | *not described yet* |
| 11 | [`fockMatrixCoeff_eq_fockInner`](11-fockMatrixCoeff_eq_fockInner.md) | lemma | 270–313 | — | — | ⬜ | *not described yet* |
| 12 | [`pairHom`](12-pairHom.md) | def | 316–338 | — | — | ⬜ | *not described yet* |
| 13 | [`coe_pairHom`](13-coe_pairHom.md) | lemma | 341–345 | — | — | ⬜ | *not described yet* |
| 14 | [`norm_pairHom_le`](14-norm_pairHom_le.md) | lemma | 348–368 | — | — | ⬜ | *not described yet* |
| 15 | [`detTwist`](15-detTwist.md) | def | 371–378 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_realWeil_le`](16-norm_realWeil_le.md) | lemma | 381–388 | — | — | ⬜ | *not described yet* |
| 17 | [`isUnitaryRep_detTwist`](17-isUnitaryRep_detTwist.md) | lemma | 391–419 | — | — | ⬜ | *not described yet* |
| 18 | [`isDerivedAction_detTwist`](18-isDerivedAction_detTwist.md) | lemma | 422–450 | — | — | ⬜ | *not described yet* |
| 19 | [`fockInner_detTwist_pos`](19-fockInner_detTwist_pos.md) | lemma | 453–494 | — | — | ⬜ | *not described yet* |
| 20 | [`_root_.New.OscillatorRep`](20-_root_.New.OscillatorRep.md) | structure | 497–518 | — | — | ⬜ | *not described yet* |
| 21 | [`_root_.New.OscillatorPair`](21-_root_.New.OscillatorPair.md) | structure | 521–530 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `weilDeriv_single_kronecker_one`, `weilDeriv_one_kronecker_single`](22-weilDeriv_single_kronecker_one-and-1-more.md) | theorems | 533–553 | — | — | ⬜ | *not described yet* |
| 23 | [`oscillatorRep_detTwist_inr`](23-oscillatorRep_detTwist_inr.md) | lemma | 556–585 | — | — | ⬜ | *not described yet* |
| 24 | [`oscillatorRep_detTwist_inl`](24-oscillatorRep_detTwist_inl.md) | lemma | 588–620 | — | — | ⬜ | *not described yet* |
| 25 | [`oscillatorPair_detTwist`](25-oscillatorPair_detTwist.md) | lemma | 623–637 | — | — | ⬜ | *not described yet* |
| 26 | [`principalMinor_kronecker_one`](26-principalMinor_kronecker_one.md) | lemma | 640–649 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean`](../../../DiscreteSeries/FlenstedJensen/RightDerivatives.lean/README.md) · [`src/Lib/Weil/Fock/PolynomialVectors.lean`](../PolynomialVectors.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Theta/LocalCorrespondence.lean`](../../../DiscreteSeries/Theta/LocalCorrespondence.lean/README.md) · [`src/Lib/Weil/DualPair/WeilAction.lean`](../../DualPair/WeilAction.lean/README.md)
<!-- /frag:index -->
