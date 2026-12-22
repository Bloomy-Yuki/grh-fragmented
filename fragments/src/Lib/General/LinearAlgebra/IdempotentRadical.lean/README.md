<!-- frag:readme file src/Lib/General/LinearAlgebra/IdempotentRadical.lean -->
# `src/Lib/General/LinearAlgebra/IdempotentRadical.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 208 · **Fragments:** 10 · **Reviewed:** 0/10 · **Source:** [IdempotentRadical.lean](../../../../../../src/Lib/General/LinearAlgebra/IdempotentRadical.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–18 | — | — | ⬜ | *not described yet* |
| 2 | [`upperBlocks`](02-upperBlocks.md) | def | 21–32 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `mem_upperBlocks_iff`, `mul_mul_one_sub_mem_upperBlocks`, `mul_eq_zero_of_mem_upperBlocks`, `mul_mem_upperBlocks_left`, `mul_mem_upperBlocks_right`](03-mem_upperBlocks_iff-and-4-more.md) | theorems | 35–69 | — | — | ⬜ | *not described yet* |
| 4 | [`radicalHom`](04-radicalHom.md) | def | 72–85 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `coe_radicalHom`, `coe_radicalHom_of_mem`, `coe_radicalHom_mul_idempotent`, `continuous_radicalHom`](05-coe_radicalHom-and-3-more.md) | theorems | 88–112 | — | — | ⬜ | *not described yet* |
| 6 | [`aeval_sub_aeval_mem_upperBlocks`](06-aeval_sub_aeval_mem_upperBlocks.md) | lemma | 115–134 | — | — | ⬜ | *not described yet* |
| 7 | [`mul_mul_eq_mul_of_aeval`](07-mul_mul_eq_mul_of_aeval.md) | lemma | 137–144 | — | — | ⬜ | *not described yet* |
| 8 | [`semiconjBy_one_add_aeval_sub`](08-semiconjBy_one_add_aeval_sub.md) | lemma | 147–165 | — | — | ⬜ | *not described yet* |
| 9 | [`radicalHom_mul_mul_sub_mem_upperBlocks`](09-radicalHom_mul_mul_sub_mem_upperBlocks.md) | lemma | 168–186 | — | — | ⬜ | *not described yet* |
| 10 | [`semiconjBy_radicalHom_aeval_sub`](10-semiconjBy_radicalHom_aeval_sub.md) | lemma | 189–208 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/MatrixPolynomials.lean`](../MatrixPolynomials.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/TestFunction.lean`](../../../Adelic/TraceFormula/TestFunction.lean/README.md) · [`src/Lib/Shimura/TraceFormula/MarkedDefiniteSums.lean`](../../../Shimura/TraceFormula/MarkedDefiniteSums.lean/README.md)
<!-- /frag:index -->
