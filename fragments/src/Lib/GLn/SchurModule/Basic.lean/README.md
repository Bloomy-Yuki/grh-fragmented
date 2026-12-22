<!-- frag:readme file src/Lib/GLn/SchurModule/Basic.lean -->
# `src/Lib/GLn/SchurModule/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 862 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [Basic.lean](../../../../../../src/Lib/GLn/SchurModule/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `borelMul`, `diagramWeight`, `MatrixPoly`, `Tableau`, `jet`, `fockPairing`, `minor`, `nabla`, `tableauPoly`, `GL.alternant`](02-borelMul-and-9-more.md) | definitions | 63–131 | — | — | ⬜ | *not described yet* |
| 3 | [`IsTableauBasis`](03-IsTableauBasis.md) | def | 134–147 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `IsTableauBasis.linearIndepOn`, `IsTableauBasis.mem_span`, `IsTableauBasis.weyl_character_formula`](04-IsTableauBasis.linearIndepOn-and-2-more.md) | theorems | 150–174 | — | — | ⬜ | *not described yet* |
| 5 | [`IsTableauBasis.of_linearIndepOn_of_mem_span_of_character`](05-IsTableauBasis.of_linearIndepOn_of_mem_span_of_character.md) | lemma | 177–189 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `BasisTableau`, `rankAt`, `GL.rowEquivFin`, `WeylIndexFamily`, `WeylIndex`, `nablaFamily`, `nablaBasis`, `highestPoly`, `detPow`, `GL.genericMatrixAt`](06-BasisTableau-and-9-more.md) | definitions | 192–250 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `hookNumber`, `schurDetExp`, `FitsRanks`, `rowSubst`, `permArray`, `instance : CoeOut (∀ τ : Φ, n τ ≃ Fin (rankAt n τ)) (∀ τ :…`, `GL.nablaCombination`, `GL.evalMatrix`](07-hookNumber-and-7-more.md) | definitions | 253–303 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `GL.genericMatrixAt_map_evalMatrix`, `jet_eq_sum`, `jet_monomial`](08-GL.genericMatrixAt_map_evalMatrix-and-2-more.md) | theorems | 306–330 | — | — | ⬜ | *not described yet* |
| 9 | [`prod_factorial_add_single`](09-prod_factorial_add_single.md) | lemma | 333–341 | — | — | ⬜ | *not described yet* |
| 10 | [`jet_mul_X`](10-jet_mul_X.md) | lemma | 344–353 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `fockPairing_monomial`, `fockPairing_C`, `fockPairing_mul_X`](11-fockPairing_monomial-and-2-more.md) | theorems | 356–373 | — | — | ⬜ | *not described yet* |
| 12 | [`schur`](12-schur.md) | def | 376–387 | — | — | ⬜ | *not described yet* |
| 13 | [`sum_schur_smul_eq_rowSubst_of_exists`](13-sum_schur_smul_eq_rowSubst_of_exists.md) | lemma | 390–403 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `tableauWeight`, `weylKernel`, `weylGram`](14-tableauWeight-and-2-more.md) | definitions | 406–429 | — | — | ⬜ | *not described yet* |
| 15 | [`sum_weylGram_smul_eq_weylKernel_of_exists`](15-sum_weylGram_smul_eq_weylKernel_of_exists.md) | lemma | 432–457 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `weylGramOver`, `toPoly`, `weylEval`, `linSubst`](16-weylGramOver-and-3-more.md) | definitions | 460–486 | — | — | ⬜ | *not described yet* |
| 17 | [`pderiv_linSubst`](17-pderiv_linSubst.md) | lemma | 489–503 | — | — | ⬜ | *not described yet* |
| 18 | [`fockPairing_linSubst`](18-fockPairing_linSubst.md) | lemma | 506–521 | — | — | ⬜ | *not described yet* |
| 19 | [`Monomials`](19-Monomials.md) | abbrev | 524–528 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `linSubst_eq_bind₁`, `linSubst_one`, `linSubst_mul`, `map_linSubst`, `Monomials.degree_eq`, `Monomials.isHomogeneous_linSubst`, `sum_monomials_eq_of_isHomogeneous`](20-linSubst_eq_bind1-and-6-more.md) | theorems | 531–572 | — | — | ⬜ | *not described yet* |
| 21 | [`symPowMatrix`](21-symPowMatrix.md) | def | 575–585 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `exponentOf`, `polyOfCoeffs`](22-exponentOf-and-1-more.md) | definitions | 588–601 | — | — | ⬜ | *not described yet* |
| 23 | [`symPowMatrix_map`](23-symPowMatrix_map.md) | lemma | 604–609 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_nabla`](24-mem_nabla.md) | lemma | 612–656 | — | — | ⬜ | *not described yet* |
| 25 | [`instance : SetLike.GradedMonoid (nabla R c)`](25-instance-SetLike.GradedMonoid-nabla-R-c.md) | instance | 659–665 | — | — | ⬜ | *not described yet* |
| 26 | [`minor_mem_nabla`](26-minor_mem_nabla.md) | lemma | 668–697 | — | — | ⬜ | *not described yet* |
| 27 | [`rowSubst_mem_nabla`](27-rowSubst_mem_nabla.md) | lemma | 700–719 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `rowSubst_rowSubst`, `rowSubst_one`, `fockPairing_eq_sum`, `fockPairing_comm`, `map_jet`](28-rowSubst_rowSubst-and-4-more.md) | theorems | 722–757 | — | — | ⬜ | *not described yet* |
| 29 | [`map_fockPairing`](29-map_fockPairing.md) | lemma | 760–767 | — | — | ⬜ | *not described yet* |
| 30 | [`fockPairing_rowSubst`](30-fockPairing_rowSubst.md) | lemma | 770–805 | — | — | ⬜ | *not described yet* |
| 31 | [`fockPairing_star_self_pos`](31-fockPairing_star_self_pos.md) | lemma | 808–820 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `diagramWeight_apply`, `diagramWeight_add`, `map_nablaBasis`, `map_highestPoly`, `map_detPow`](32-diagramWeight_apply-and-4-more.md) | theorems | 823–852 | — | — | ⬜ | *not described yet* |
| 33 | [`detPow_zero`](33-detPow_zero.md) | lemma | 855–862 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Base.lean`](../../../Base.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Theta/FockDualPair.lean`](../../../DiscreteSeries/Theta/FockDualPair.lean/README.md) · [`src/Lib/GLn/SchurModule/MinorBasis.lean`](../MinorBasis.lean/README.md) · [`src/Lib/General/Algebra/IntegralPowerSeries.lean`](../../../General/Algebra/IntegralPowerSeries.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../../Shimura/Uniformisation/HolomorphicFamilies.lean/README.md) · [`src/New/Spanning/RemainingTerms/FrameCount.lean`](../../../../New/Spanning/RemainingTerms/FrameCount.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/InvariantAverage.lean`](../../../../New/UpperBound/ElementaryDivisors/InvariantAverage.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/TwistingData.lean`](../../../../New/UpperBound/ElementaryDivisors/TwistingData.lean/README.md)
<!-- /frag:index -->
