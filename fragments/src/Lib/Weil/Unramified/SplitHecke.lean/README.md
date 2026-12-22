<!-- frag:readme file src/Lib/Weil/Unramified/SplitHecke.lean -->
# `src/Lib/Weil/Unramified/SplitHecke.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 570 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [SplitHecke.lean](../../../../../../src/Lib/Weil/Unramified/SplitHecke.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `maxCompactAt`, `heckeSplit`](02-maxCompactAt-and-1-more.md) | definitions | 62–71 | — | — | ⬜ | *not described yet* |
| 3 | [`heckeSplit_eq_heckeFun`](03-heckeSplit_eq_heckeFun.md) | lemma | 74–78 | — | — | ⬜ | *not described yet* |
| 4 | [`sphericalAt`](04-sphericalAt.md) | abbrev | 81–83 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `FinPlace.IsSplit.star`, `Gf.supportedOn_star`](05-FinPlace.IsSplit.star-and-1-more.md) | theorems | 86–93 | — | — | ⬜ | *not described yet* |
| 6 | [`levelSpace_le_sphericalAt`](06-levelSpace_le_sphericalAt.md) | lemma | 96–108 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `mem_sphericalAt_iff`, `map_heckeSplit`](07-mem_sphericalAt_iff-and-1-more.md) | theorems | 111–123 | — | — | ⬜ | *not described yet* |
| 8 | [`heckeSplit_comm_of_trivialOn`](08-heckeSplit_comm_of_trivialOn.md) | lemma | 126–135 | — | — | ⬜ | *not described yet* |
| 9 | [`heckeSplit_star`](09-heckeSplit_star.md) | lemma | 138–186 | — | — | ⬜ | *not described yet* |
| 10 | [`heckeSplit_dual`](10-heckeSplit_dual.md) | lemma | 189–196 | — | — | ⬜ | *not described yet* |
| 11 | [`heckeSplit_comm_of_atPlace_mem`](11-heckeSplit_comm_of_atPlace_mem.md) | lemma | 199–220 | — | — | ⬜ | *not described yet* |
| 12 | [`heckeSplit_adjoint`](12-heckeSplit_adjoint.md) | lemma | 223–240 | — | — | ⬜ | *not described yet* |
| 13 | [`heckeSplit_mem_levelSpace`](13-heckeSplit_mem_levelSpace.md) | lemma | 243–253 | — | — | ⬜ | *not described yet* |
| 14 | [`isHeckeFunction_basicDoubleCoset_inv`](14-isHeckeFunction_basicDoubleCoset_inv.md) | lemma | 256–267 | — | — | ⬜ | *not described yet* |
| 15 | [`heckeSplit_comm`](15-heckeSplit_comm.md) | lemma | 270–296 | — | — | ⬜ | *not described yet* |
| 16 | [`eigenvector_of_pow_adjoint`](16-eigenvector_of_pow_adjoint.md) | lemma | 299–321 | — | — | ⬜ | *not described yet* |
| 17 | [`IsUnitary.le_span_joint_eigenvectors`](17-IsUnitary.le_span_joint_eigenvectors.md) | lemma | 324–365 | — | — | ⬜ | *not described yet* |
| 18 | [`IsUnitary.le_span_hecke_eigenvectors`](18-IsUnitary.le_span_hecke_eigenvectors.md) | lemma | 368–387 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `heckePolyEval`, `heckePolyOp`, `HasHeckePolynomial`](19-heckePolyEval-and-2-more.md) | definitions | 390–419 | — | — | ⬜ | *not described yet* |
| 20 | [`hasHeckePolynomial_of_heckeSplit`](20-hasHeckePolynomial_of_heckeSplit.md) | theorem | 422–449 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `HasHeckePolynomial.smul`, `map_heckePolyOp`, `heckePolyOp_adjoint`](21-HasHeckePolynomial.smul-and-2-more.md) | theorems | 452–478 | — | — | ⬜ | *not described yet* |
| 22 | [`sum_coeff_invOfUnit_smul_eq`](22-sum_coeff_invOfUnit_smul_eq.md) | lemma | 481–509 | — | — | ⬜ | *not described yet* |
| 23 | [`heckeSplit_mem_of_heckePolyOp`](23-heckeSplit_mem_of_heckePolyOp.md) | theorem | 512–543 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_heckeSplit_eq_smul`](24-exists_heckeSplit_eq_smul.md) | theorem | 546–570 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/Eigenvalues.lean`](../../../General/LinearAlgebra/Eigenvalues.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeGL.lean`](../HeckeGL.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/OffPlace.lean`](../../../Adelic/TraceFormula/OffPlace.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/CommutingHeckeFamilies.lean`](../../../GaloisRep/BaseChange/CommutingHeckeFamilies.lean/README.md) · [`src/Lib/GaloisRep/Main/Defs.lean`](../../../GaloisRep/Main/Defs.lean/README.md) · [`src/Lib/Shimura/HeckeTower/Model.lean`](../../../Shimura/HeckeTower/Model.lean/README.md)
<!-- /frag:index -->
