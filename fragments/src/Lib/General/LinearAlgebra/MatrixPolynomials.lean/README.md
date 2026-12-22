<!-- frag:readme file src/Lib/General/LinearAlgebra/MatrixPolynomials.lean -->
# `src/Lib/General/LinearAlgebra/MatrixPolynomials.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 248 · **Fragments:** 13 · **Reviewed:** 0/13 · **Source:** [MatrixPolynomials.lean](../../../../../../src/Lib/General/LinearAlgebra/MatrixPolynomials.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–38 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Rows.variableMinor`](02-New.Rows.variableMinor.md) | def | 41–45 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Rows.variableMinor_ne_zero`](03-New.Rows.variableMinor_ne_zero.md) | lemma | 48–62 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `New.IsTraceNondeg`, `New.HasNoSmallRelations`](04-New.IsTraceNondeg-and-1-more.md) | definitions | 65–83 | — | — | ⬜ | *not described yet* |
| 5 | [`New.det_eval_eq_zero_iff_not_linearIndependent`](05-New.det_eval_eq_zero_iff_not_linearIndependent.md) | lemma | 86–105 | — | — | ⬜ | *not described yet* |
| 6 | [`star_aeval`](06-star_aeval.md) | lemma | 108–130 | — | — | ⬜ | *not described yet* |
| 7 | [`map_aeval_matrix`](07-map_aeval_matrix.md) | lemma | 133–140 | — | — | ⬜ | *not described yet* |
| 8 | [`twistedNorm_map_eq_prod`](08-twistedNorm_map_eq_prod.md) | lemma | 143–156 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `aeval_semiconj`, `commute_conjTranspose_aeval`](09-aeval_semiconj-and-1-more.md) | theorems | 159–174 | — | — | ⬜ | *not described yet* |
| 10 | [`charpoly_dvd_charpoly_aeval_comp`](10-charpoly_dvd_charpoly_aeval_comp.md) | lemma | 177–190 | — | — | ⬜ | *not described yet* |
| 11 | [`isUnit_aeval_iff_isCoprime`](11-isUnit_aeval_iff_isCoprime.md) | lemma | 193–211 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_gl_map_eq_of_fixed`](12-exists_gl_map_eq_of_fixed.md) | lemma | 214–228 | — | — | ⬜ | *not described yet* |
| 13 | [`twistedNorm_diagGL`](13-twistedNorm_diagGL.md) | lemma | 231–248 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/BaseChange/Defs.lean`](../../../GaloisRep/BaseChange/Defs.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Hilbert90/TameActions.lean`](../../../GaloisRep/Hilbert90/TameActions.lean/README.md) · [`src/Lib/General/LinearAlgebra/IdempotentRadical.lean`](../IdempotentRadical.lean/README.md) · [`src/Lib/LocalGL/Green/CuspidalFunctions.lean`](../../../LocalGL/Green/CuspidalFunctions.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/FlatClosure.lean`](../../../Shimura/ThetaModuli/FlatClosure.lean/README.md)
<!-- /frag:index -->
