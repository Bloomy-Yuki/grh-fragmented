<!-- frag:readme file src/Lib/GLn/SchurModule/MinorBasis.lean -->
# `src/Lib/GLn/SchurModule/MinorBasis.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 932 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [MinorBasis.lean](../../../../../../src/Lib/GLn/SchurModule/MinorBasis.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [`columnOrder`](02-columnOrder.md) | def | 68–72 | — | — | ⬜ | *not described yet* |
| 3 | [`columnOrder_lt_of_eq_above`](03-columnOrder_lt_of_eq_above.md) | lemma | 75–79 | — | — | ⬜ | *not described yet* |
| 4 | [`HasLeadingTerm`](04-HasLeadingTerm.md) | abbrev | 82–85 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `HasLeadingTerm.degree_le`, `HasLeadingTerm.coeff_eq`, `HasLeadingTerm.mul`, `HasLeadingTerm.of_monomial`, `HasLeadingTerm.prod`](05-HasLeadingTerm.degree_le-and-4-more.md) | theorems | 88–119 | — | — | ⬜ | *not described yet* |
| 6 | [`HasLeadingTerm.sum`](06-HasLeadingTerm.sum.md) | lemma | 122–142 | — | — | ⬜ | *not described yet* |
| 7 | [`HasLeadingTerm.finsuppProd_pow`](07-HasLeadingTerm.finsuppProd_pow.md) | lemma | 145–154 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `rowExpansion`, `interlacing`](08-rowExpansion-and-1-more.md) | definitions | 157–171 | — | — | ⬜ | *not described yet* |
| 9 | [`mem_interlacing_iff`](09-mem_interlacing_iff.md) | lemma | 174–175 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `columnWeight`, `ColouredTableau`, `minorProduct`](10-columnWeight-and-2-more.md) | definitions | 178–193 | — | — | ⬜ | *not described yet* |
| 11 | [`diagramWeight_eq_columnWeight`](11-diagramWeight_eq_columnWeight.md) | lemma | 196–204 | — | — | ⬜ | *not described yet* |
| 12 | [`minorProduct_mem_nabla`](12-minorProduct_mem_nabla.md) | lemma | 207–215 | — | — | ⬜ | *not described yet* |
| 13 | [`hasLeadingTerm_rowExpansion_minor_border`](13-hasLeadingTerm_rowExpansion_minor_border.md) | lemma | 218–251 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_bordering`](14-exists_bordering.md) | lemma | 254–324 | — | — | ⬜ | *not described yet* |
| 15 | [`_root_.Matrix.det_pow_eq_det_sub_mul_geom_sum`](15-_root_.Matrix.det_pow_eq_det_sub_mul_geom_sum.md) | lemma | 327–341 | — | — | ⬜ | *not described yet* |
| 16 | [`alternant_succ`](16-alternant_succ.md) | lemma | 344–398 | — | — | ⬜ | *not described yet* |
| 17 | [`MvPolynomial.aevalTower_apply`](17-MvPolynomial.aevalTower_apply.md) | lemma | 401–416 | — | — | ⬜ | *not described yet* |
| 18 | [`columnOrder_lt_of_forall_add_ite_eq`](18-columnOrder_lt_of_forall_add_ite_eq.md) | lemma | 419–441 | — | — | ⬜ | *not described yet* |
| 19 | [`degree_rowExpansion_mem_interlacing`](19-degree_rowExpansion_mem_interlacing.md) | lemma | 444–558 | — | — | ⬜ | *not described yet* |
| 20 | [`HasLeadingTerm.leadingCoeff_mem_nabla`](20-HasLeadingTerm.leadingCoeff_mem_nabla.md) | lemma | 561–642 | — | — | ⬜ | *not described yet* |
| 21 | [`IsStdMinorFamily`](21-IsStdMinorFamily.md) | structure | 645–676 | — | — | ⬜ | *not described yet* |
| 22 | [`HasLeadingTerm.rowExpansion_combination`](22-HasLeadingTerm.rowExpansion_combination.md) | lemma | 679–701 | — | — | ⬜ | *not described yet* |
| 23 | [`linearIndependent_of_hasLeadingTerm`](23-linearIndependent_of_hasLeadingTerm.md) | lemma | 704–728 | — | — | ⬜ | *not described yet* |
| 24 | [`nabla_le_span_of_hasLeadingTerm`](24-nabla_le_span_of_hasLeadingTerm.md) | lemma | 731–792 | — | — | ⬜ | *not described yet* |
| 25 | [`antitone_columnWeight_curry`](25-antitone_columnWeight_curry.md) | lemma | 795–805 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_isStdMinorFamily_of_isEmpty`](26-exists_isStdMinorFamily_of_isEmpty.md) | lemma | 808–843 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_isStdMinorFamily`](27-exists_isStdMinorFamily.md) | lemma | 846–932 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/Basic.lean`](../Basic.lean/README.md)

**Used by files:** [`src/Lib/GLn/SchurModule/SchurMatrix.lean`](../SchurMatrix.lean/README.md)
<!-- /frag:index -->
