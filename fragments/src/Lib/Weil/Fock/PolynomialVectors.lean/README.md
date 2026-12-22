<!-- frag:readme file src/Lib/Weil/Fock/PolynomialVectors.lean -->
# `src/Lib/Weil/Fock/PolynomialVectors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 499 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [PolynomialVectors.lean](../../../../../../src/Lib/Weil/Fock/PolynomialVectors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports](01-imports.md) | imports | 2–4 | — | — | ⬜ | *not described yet* |
| 2 | [`MvPolynomial.sesqForm_apply_eq_zero_of_mul_X_eq_pderiv`](02-MvPolynomial.sesqForm_apply_eq_zero_of_mul_X_eq_pderiv.md) | lemma | 7–57 | — | — | ⬜ | *not described yet* |
| 3 | [`realWeil_vacVector_apply_zero`](03-realWeil_vacVector_apply_zero.md) | lemma | 60–79 | — | — | ⬜ | *not described yet* |
| 4 | [`fockMatrixCoeff`](04-fockMatrixCoeff.md) | abbrev | 82–87 | — | — | ⬜ | *not described yet* |
| 5 | [`fockMatrixCoeff_heisenbergDeriv_single`](05-fockMatrixCoeff_heisenbergDeriv_single.md) | lemma | 90–113 | — | — | ⬜ | *not described yet* |
| 6 | [`fockMatrixCoeff_raiseOp`](06-fockMatrixCoeff_raiseOp.md) | lemma | 116–134 | — | — | ⬜ | *not described yet* |
| 7 | [`fockMatrixCoeff_lowerOp`](07-fockMatrixCoeff_lowerOp.md) | lemma | 137–152 | — | — | ⬜ | *not described yet* |
| 8 | [`fockMatrixCoeff_raiseOp_lowerOp`](08-fockMatrixCoeff_raiseOp_lowerOp.md) | lemma | 155–164 | — | — | ⬜ | *not described yet* |
| 9 | [`fockInner_X_mul`](09-fockInner_X_mul.md) | lemma | 167–178 | — | — | ⬜ | *not described yet* |
| 10 | [`fockInner_polyVector`](10-fockInner_polyVector.md) | lemma | 181–197 | — | — | ⬜ | *not described yet* |
| 11 | [`fockInner_polyVector_monomial`](11-fockInner_polyVector_monomial.md) | lemma | 200–216 | — | — | ⬜ | *not described yet* |
| 12 | [`denseRange_polyVector`](12-denseRange_polyVector.md) | lemma | 219–242 | — | — | ⬜ | *not described yet* |
| 13 | [`hasDerivAt_det_posProj_add_mul`](13-hasDerivAt_det_posProj_add_mul.md) | lemma | 245–269 | — | — | ⬜ | *not described yet* |
| 14 | [`star_mul_sign_eq_neg_sign_mul_of_hasDerivAt`](14-star_mul_sign_eq_neg_sign_mul_of_hasDerivAt.md) | lemma | 272–288 | — | — | ⬜ | *not described yet* |
| 15 | [`differentiableAt_realWeil_polyVector`](15-differentiableAt_realWeil_polyVector.md) | lemma | 291–327 | — | — | ⬜ | *not described yet* |
| 16 | [`valueAt_zero_polyVector_glOp_one`](16-valueAt_zero_polyVector_glOp_one.md) | lemma | 330–335 | — | — | ⬜ | *not described yet* |
| 17 | [`fockInner_raiseOp_eq_of_hasDerivAt`](17-fockInner_raiseOp_eq_of_hasDerivAt.md) | lemma | 338–367 | — | — | ⬜ | *not described yet* |
| 18 | [`fockInner_lowerOp_eq_of_hasDerivAt`](18-fockInner_lowerOp_eq_of_hasDerivAt.md) | lemma | 370–398 | — | — | ⬜ | *not described yet* |
| 19 | [`hasDerivAt_realWeil`](19-hasDerivAt_realWeil.md) | theorem | 401–499 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Theta/FockDualPair.lean`](../../../DiscreteSeries/Theta/FockDualPair.lean/README.md) · [`src/Lib/General/LinearAlgebra/MatricesNearIdentity.lean`](../../../General/LinearAlgebra/MatricesNearIdentity.lean/README.md) · [`src/Lib/Weil/Fock/WeightedNorms.lean`](../WeightedNorms.lean/README.md)

**Used by files:** [`src/Lib/Weil/Construction/VacuumProjections.lean`](../../Construction/VacuumProjections.lean/README.md) · [`src/Lib/Weil/Fock/OscillatorPair.lean`](../OscillatorPair.lean/README.md)
<!-- /frag:index -->
