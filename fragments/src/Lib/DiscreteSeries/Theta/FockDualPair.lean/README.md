<!-- frag:readme file src/Lib/DiscreteSeries/Theta/FockDualPair.lean -->
# `src/Lib/DiscreteSeries/Theta/FockDualPair.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 786 · **Fragments:** 42 · **Reviewed:** 0/42 · **Source:** [FockDualPair.lean](../../../../../../src/Lib/DiscreteSeries/Theta/FockDualPair.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`Fock.raiseOp_comm`](02-Fock.raiseOp_comm.md) | theorem | 66–74 | — | — | ⬜ | *not described yet* |
| 3 | [`Fock.lowerOp_comm`](03-Fock.lowerOp_comm.md) | theorem | 77–85 | — | — | ⬜ | *not described yet* |
| 4 | [`Fock.lowerOp_raiseOp`](04-Fock.lowerOp_raiseOp.md) | theorem | 88–97 | — | — | ⬜ | *not described yet* |
| 5 | [`Fock.canonical_commutation`](05-Fock.canonical_commutation.md) | theorem | 100–107 | — | — | ⬜ | *not described yet* |
| 6 | [`pairSign`](06-pairSign.md) | def | 110–113 | — | — | ⬜ | *not described yet* |
| 7 | [`FockDualPair`](07-FockDualPair.md) | structure | 116–127 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `FockDualPair.std`, `swap`](08-FockDualPair.std-and-1-more.md) | definitions | 130–154 | — | — | ⬜ | *not described yet* |
| 9 | [`swap_swap`](09-swap_swap.md) | theorem | 157–160 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `varSign`, `indexSign`, `vacuumWeight`, `relWeight`, `centredParam`](10-varSign-and-4-more.md) | definitions | 163–189 | — | — | ⬜ | *not described yet* |
| 11 | [`_root_.New.Fock.glOp_commutator`](11-_root_.New.Fock.glOp_commutator.md) | theorem | 192–211 | — | — | ⬜ | *not described yet* |
| 12 | [`_root_.New.Fock.glOp_neg`](12-_root_.New.Fock.glOp_neg.md) | theorem | 214–223 | — | — | ⬜ | *not described yet* |
| 13 | [`oscRowsUnit`](13-oscRowsUnit.md) | def | 226–232 | — | — | ⬜ | *not described yet* |
| 14 | [`sum_glOp_commutator`](14-sum_glOp_commutator.md) | theorem | 235–253 | — | — | ⬜ | *not described yet* |
| 15 | [`_root_.New.ite_units_eq_mul_ite_units_eq`](15-_root_.New.ite_units_eq_mul_ite_units_eq.md) | theorem | 256–264 | — | — | ⬜ | *not described yet* |
| 16 | [`oscRowsUnit_commutator`](16-oscRowsUnit_commutator.md) | theorem | 267–291 | — | — | ⬜ | *not described yet* |
| 17 | [`_root_.New.single_mul_single_sub_single_mul_single`](17-_root_.New.single_mul_single_sub_single_mul_single.md) | theorem | 294–301 | — | — | ⬜ | *not described yet* |
| 18 | [`oscRows`](18-oscRows.md) | def | 304–328 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `oscRows_apply`, `oscRows_E`](19-oscRows_apply-and-1-more.md) | theorems | 331–341 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `fockLaplacian`, `polarisation`, `IsMatchedPair`, `IsTermwiseHarmonic`, `IsLaplaceHarmonic`](20-fockLaplacian-and-4-more.md) | definitions | 344–374 | — | — | ⬜ | *not described yet* |
| 21 | [`IsPreJointHarmonic`](21-IsPreJointHarmonic.md) | structure | 377–391 | — | — | ⬜ | *not described yet* |
| 22 | [`IsJointHighest`](22-IsJointHighest.md) | structure | 394–406 | — | — | ⬜ | *not described yet* |
| 23 | [`swap_indexSign`](23-swap_indexSign.md) | theorem | 409–412 | — | — | ⬜ | *not described yet* |
| 24 | [`swap_oscRows_E`](24-swap_oscRows_E.md) | theorem | 415–445 | — | — | ⬜ | *not described yet* |
| 25 | [`IsMatch`](25-IsMatch.md) | structure | 448–469 | — | — | ⬜ | *not described yet* |
| 26 | [`IsJointHarmonic`](26-IsJointHarmonic.md) | structure | 472–480 | — | — | ⬜ | *not described yet* |
| 27 | [`FockDualPair.IsMatchedPair.swap`](27-FockDualPair.IsMatchedPair.swap.md) | theorem | 483–512 | — | — | ⬜ | *not described yet* |
| 28 | [`IsMatch.swap`](28-IsMatch.swap.md) | theorem | 515–522 | — | — | ⬜ | *not described yet* |
| 29 | [`FockDualPair.IsJointHighest.swap`](29-FockDualPair.IsJointHighest.swap.md) | theorem | 525–538 | — | — | ⬜ | *not described yet* |
| 30 | [`IsJointHarmonic.swap`](30-IsJointHarmonic.swap.md) | theorem | 541–549 | — | — | ⬜ | *not described yet* |
| 31 | [`oscRows_E_eq_polarisation_sub`](31-oscRows_E_eq_polarisation_sub.md) | theorem | 552–573 | — | — | ⬜ | *not described yet* |
| 32 | [`instance : NormedAddCommGroup (MvPolynomial ι ℂ)`](32-instance-NormedAddCommGroup-MvPolynomial-C.md) | instance | 576–593 | — | — | ⬜ | *not described yet* |
| 33 | [`instance : InnerProductSpace ℂ (MvPolynomial ι ℂ)`](33-instance-InnerProductSpace-C-MvPolynomial-C.md) | instance | 596–596 | — | — | ⬜ | *not described yet* |
| 34 | [`inner_X_mul`](34-inner_X_mul.md) | theorem | 599–604 | — | — | ⬜ | *not described yet* |
| 35 | [Short definitions: `polyDegreeLE`, `instance {j : ℤ} : Module.Finite ℂ (polyDegreeLE (ι`](35-polyDegreeLE-and-1-more.md) | definitions | 607–618 | — | — | ⬜ | *not described yet* |
| 36 | [Short theorems: `X_mul_mem_polyDegreeLE`, `pderiv_mem_polyDegreeLE`](36-X_mul_mem_polyDegreeLE-and-1-more.md) | theorems | 621–632 | — | — | ⬜ | *not described yet* |
| 37 | [`glOp_mem_polyDegreeLE`](37-glOp_mem_polyDegreeLE.md) | theorem | 635–646 | — | — | ⬜ | *not described yet* |
| 38 | [`perpInDegree`](38-perpInDegree.md) | abbrev | 649–652 | — | — | ⬜ | *not described yet* |
| 39 | [`eq_zero_of_mem_perpInDegree`](39-eq_zero_of_mem_perpInDegree.md) | theorem | 655–659 | — | — | ⬜ | *not described yet* |
| 40 | [`fockLaplacian_eq_zero`](40-fockLaplacian_eq_zero.md) | theorem | 662–711 | — | — | ⬜ | *not described yet* |
| 41 | [`isLaplaceHarmonic_of_isKHighest`](41-isLaplaceHarmonic_of_isKHighest.md) | theorem | 714–753 | — | — | ⬜ | *not described yet* |
| 42 | [`mapsTo_perpInDegree`](42-mapsTo_perpInDegree.md) | theorem | 756–786 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Rigidity/RepresentationsAndCasimirs.lean`](../../Rigidity/RepresentationsAndCasimirs.lean/README.md) · [`src/Lib/GLn/SchurModule/Basic.lean`](../../../GLn/SchurModule/Basic.lean/README.md) · [`src/Lib/General/Algebra/MultivariatePolynomials.lean`](../../../General/Algebra/MultivariatePolynomials.lean/README.md) · [`src/Lib/Weil/Fock/Basic.lean`](../../../Weil/Fock/Basic.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Theta/BlockRule.lean`](../BlockRule.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/CasimirComparison.lean`](../CasimirComparison.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/FockJointHarmonics.lean`](../FockJointHarmonics.lean/README.md) · [`src/Lib/Weil/Fock/PolynomialVectors.lean`](../../../Weil/Fock/PolynomialVectors.lean/README.md)
<!-- /frag:index -->
