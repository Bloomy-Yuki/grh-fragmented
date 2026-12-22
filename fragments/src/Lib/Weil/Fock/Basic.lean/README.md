<!-- frag:readme file src/Lib/Weil/Fock/Basic.lean -->
# `src/Lib/Weil/Fock/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1005 · **Fragments:** 40 · **Reviewed:** 0/40 · **Source:** [Basic.lean](../../../../../../src/Lib/Weil/Fock/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [`realHeisenberg`](02-realHeisenberg.md) | def | 71–86 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `realVac`, `posProj`, `holomorphicCoord`](03-realVac-and-2-more.md) | definitions | 89–102 | — | — | ⬜ | *not described yet* |
| 4 | [`holomorphicCoord_eq`](04-holomorphicCoord_eq.md) | lemma | 105–107 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `raiseOp`, `lowerOp`, `glOp`, `weilDeriv`, `heisenbergDeriv`](05-raiseOp-and-4-more.md) | definitions | 110–143 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `posProj_mul_posProj`, `conjTranspose_posProj`, `conjTranspose_signMatrix`, `posProj_mul_self`](06-posProj_mul_posProj-and-3-more.md) | theorems | 146–188 | — | — | ⬜ | *not described yet* |
| 7 | [`signMatrix_eq_posProj_sub`](07-signMatrix_eq_posProj_sub.md) | theorem | 191–197 | — | — | ⬜ | *not described yet* |
| 8 | [`principalMinor_sign_eq_det`](08-principalMinor_sign_eq_det.md) | theorem | 200–213 | — | — | ⬜ | *not described yet* |
| 9 | [`realMultiplier`](09-realMultiplier.md) | def | 216–218 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_realMultiplier_le`](10-norm_realMultiplier_le.md) | theorem | 221–235 | — | — | ⬜ | *not described yet* |
| 11 | [`beta_mul_realVac`](11-beta_mul_realVac.md) | lemma | 238–272 | — | — | ⬜ | *not described yet* |
| 12 | [`integrable_exp_mul_realVac`](12-integrable_exp_mul_realVac.md) | lemma | 275–298 | — | — | ⬜ | *not described yet* |
| 13 | [`integral_exp_holomorphicCoord`](13-integral_exp_holomorphicCoord.md) | lemma | 301–326 | — | — | ⬜ | *not described yet* |
| 14 | [`isVacuum_realVac`](14-isVacuum_realVac.md) | instance | 329–369 | — | — | ⬜ | *not described yet* |
| 15 | [`norm_holomorphicCoord`](15-norm_holomorphicCoord.md) | lemma | 372–375 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_norm_eval_le_exp`](16-exists_norm_eval_le_exp.md) | lemma | 378–404 | — | — | ⬜ | *not described yet* |
| 17 | [`realCoordSum`](17-realCoordSum.md) | def | 407–441 | — | — | ⬜ | *not described yet* |
| 18 | [`unitary_smul_eq_mulVec`](18-unitary_smul_eq_mulVec.md) | lemma | 444–445 | — | — | ⬜ | *not described yet* |
| 19 | [`det_fromBlocks_mul_fromBlocks_eq_realMultiplier_mul`](19-det_fromBlocks_mul_fromBlocks_eq_realMultiplier_mul.md) | lemma | 448–477 | — | — | ⬜ | *not described yet* |
| 20 | [`realMultiplier_mul_integral_eq_one`](20-realMultiplier_mul_integral_eq_one.md) | lemma | 480–544 | — | — | ⬜ | *not described yet* |
| 21 | [`realAction`](21-realAction.md) | def | 547–560 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `fockSpace`, `realWeil`, `realHeisenbergOp`, `vacVector`, `fockInner`](22-fockSpace-and-4-more.md) | definitions | 563–606 | — | — | ⬜ | *not described yet* |
| 23 | [`differentiableAt_integral_smul_realHeisenbergOp`](23-differentiableAt_integral_smul_realHeisenbergOp.md) | lemma | 609–677 | — | — | ⬜ | *not described yet* |
| 24 | [`eval_heisenbergDeriv`](24-eval_heisenbergDeriv.md) | lemma | 680–688 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_hasDerivAt_realHeisenbergOp`](25-exists_hasDerivAt_realHeisenbergOp.md) | lemma | 691–770 | — | — | ⬜ | *not described yet* |
| 26 | [`polyVector`](26-polyVector.md) | def | 773–798 | — | — | ⬜ | *not described yet* |
| 27 | [`instance : Coe (MvPolynomial ι ℂ) (fockSpace ε)`](27-instance-Coe-MvPolynomial-C-fockSpace.md) | instance | 801–801 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `polyVector_apply`, `polyVector_one`, `hasDerivAt_realHeisenbergOp`](28-polyVector_apply-and-2-more.md) | theorems | 804–824 | — | — | ⬜ | *not described yet* |
| 29 | [`polyVector_injective`](29-polyVector_injective.md) | lemma | 827–842 | — | — | ⬜ | *not described yet* |
| 30 | [`realBoxProd`](30-realBoxProd.md) | def | 845–870 | — | — | ⬜ | *not described yet* |
| 31 | [`_root_.MeasurableEquiv.curry_apply_eq`](31-_root_.MeasurableEquiv.curry_apply_eq.md) | lemma | 873–875 | — | — | ⬜ | *not described yet* |
| 32 | [`pi_normalizedVolume`](32-pi_normalizedVolume.md) | lemma | 878–887 | — | — | ⬜ | *not described yet* |
| 33 | [`piTensor`](33-piTensor.md) | def | 890–910 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `piTensor_apply`, `piTensor_polyVector`, `fockInner_piTensor`](34-piTensor_apply-and-2-more.md) | theorems | 913–929 | — | — | ⬜ | *not described yet* |
| 35 | [`blockMatrix`](35-blockMatrix.md) | abbrev | 932–935 | — | — | ⬜ | *not described yet* |
| 36 | [`blockMatrix_preserves_signMatrix`](36-blockMatrix_preserves_signMatrix.md) | lemma | 938–949 | — | — | ⬜ | *not described yet* |
| 37 | [`blockU`](37-blockU.md) | def | 952–960 | — | — | ⬜ | *not described yet* |
| 38 | [`realMultiplier_blockU`](38-realMultiplier_blockU.md) | lemma | 963–964 | — | — | ⬜ | *not described yet* |
| 39 | [`realWeil_piTensor`](39-realWeil_piTensor.md) | lemma | 967–981 | — | — | ⬜ | *not described yet* |
| 40 | [`realBoxProd_polyVector`](40-realBoxProd_polyVector.md) | lemma | 984–1005 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/HermitianMatrices.lean`](../../../General/LinearAlgebra/HermitianMatrices.lean/README.md) · [`src/Lib/General/Measure/HaarModulus.lean`](../../../General/Measure/HaarModulus.lean/README.md) · [`src/Lib/General/Measure/IntegralOperators.lean`](../../../General/Measure/IntegralOperators.lean/README.md) · [`src/Lib/Weil/Construction/WeilOperators.lean`](../../Construction/WeilOperators.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Theta/FockDualPair.lean`](../../../DiscreteSeries/Theta/FockDualPair.lean/README.md) · [`src/Lib/Weil/Construction/AdelicRepresentation.lean`](../../Construction/AdelicRepresentation.lean/README.md) · [`src/Lib/Weil/Fock/WeightedNorms.lean`](../WeightedNorms.lean/README.md)
<!-- /frag:index -->
