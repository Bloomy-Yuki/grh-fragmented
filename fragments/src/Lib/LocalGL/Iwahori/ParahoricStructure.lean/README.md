<!-- frag:readme file src/Lib/LocalGL/Iwahori/ParahoricStructure.lean -->
# `src/Lib/LocalGL/Iwahori/ParahoricStructure.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 883 · **Fragments:** 40 · **Reviewed:** 0/40 · **Source:** [ParahoricStructure.lean](../../../../../../src/Lib/LocalGL/Iwahori/ParahoricStructure.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [`permGL`](02-permGL.md) | abbrev | 72–76 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `permGL_mem_intGL`, `diagGL_mul_permGL`, `permGL_mul_transvectionGL`](03-permGL_mem_intGL-and-2-more.md) | theorems | 79–92 | — | — | ⬜ | *not described yet* |
| 4 | [`instance : IsLocalRing 𝒪[F]`](04-instance-IsLocalRing-O-F.md) | instance | 95–96 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `residue_eq_zero_iff_valuation_lt_one`, `residue_eq_one_iff_valuation_sub_one_lt_one`](05-residue_eq_zero_iff_valuation_lt_one-and-1-more.md) | theorems | 99–107 | — | — | ⬜ | *not described yet* |
| 6 | [`instance : Finite 𝓀[F]`](06-instance-Finite-k-F.md) | instance | 110–115 | — | — | ⬜ | *not described yet* |
| 7 | [`residuePreimage`](07-residuePreimage.md) | def | 118–142 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `blockParahoric`, `dominantTorus`](08-blockParahoric-and-1-more.md) | definitions | 145–156 | — | — | ⬜ | *not described yet* |
| 9 | [`isCompact_residuePreimage`](09-isCompact_residuePreimage.md) | lemma | 159–170 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `instance {N : ℕ} {b : ℕ → ℕ} : CompactSpace (blockParahoric…`, `proIwahori`, `instance : CompactSpace (proIwahori : Subgroup (GL n F))`](10-instance-N-N-b-N-N-CompactSpace-blockParahoric-and-2-more.md) | definitions | 173–190 | — | — | ⬜ | *not described yet* |
| 11 | [`isOpen_proIwahori`](11-isOpen_proIwahori.md) | lemma | 193–194 | — | — | ⬜ | *not described yet* |
| 12 | [`IsExponent`](12-IsExponent.md) | abbrev | 197–205 | — | — | ⬜ | *not described yet* |
| 13 | [`IsIwahoriEigen`](13-IsIwahoriEigen.md) | structure | 208–217 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `normAbsChar`, `torusChar`](14-normAbsChar-and-1-more.md) | definitions | 220–233 | — | — | ⬜ | *not described yet* |
| 15 | [`torusChar_mulSingle`](15-torusChar_mulSingle.md) | lemma | 236–239 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_proIwahori_coe_eq_of_residue_unitriangular`](16-exists_proIwahori_coe_eq_of_residue_unitriangular.md) | lemma | 242–269 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_proIwahori_coe_eq`](17-exists_proIwahori_coe_eq.md) | lemma | 272–278 | — | — | ⬜ | *not described yet* |
| 18 | [`mem_proIwahori`](18-mem_proIwahori.md) | lemma | 281–299 | — | — | ⬜ | *not described yet* |
| 19 | [`mem_proIwahori_iff_of_unitriangular`](19-mem_proIwahori_iff_of_unitriangular.md) | lemma | 302–321 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `transvectionGL_mem_proIwahori`, `diagGL_mem_intGL`, `v_diag_eq_one_of_mem_proIwahori`](20-transvectionGL_mem_proIwahori-and-2-more.md) | theorems | 324–342 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_row_reduction`](21-exists_row_reduction.md) | lemma | 345–411 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_iwasawa_bruhat`](22-exists_iwasawa_bruhat.md) | lemma | 414–463 | — | — | ⬜ | *not described yet* |
| 23 | [`diagGL_conj_mem_proIwahori`](23-diagGL_conj_mem_proIwahori.md) | lemma | 466–494 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_unipotent_conj_mem_proIwahori`](24-exists_unipotent_conj_mem_proIwahori.md) | lemma | 497–513 | — | — | ⬜ | *not described yet* |
| 25 | [`conj_unitriangular_mem_proIwahori`](25-conj_unitriangular_mem_proIwahori.md) | lemma | 516–528 | — | — | ⬜ | *not described yet* |
| 26 | [`compactMean_diagGL_compactMean_diagGL`](26-compactMean_diagGL_compactMean_diagGL.md) | lemma | 531–553 | — | — | ⬜ | *not described yet* |
| 27 | [`iwahoriHeckeHom`](27-iwahoriHeckeHom.md) | def | 556–573 | — | — | ⬜ | *not described yet* |
| 28 | [`cyclicSpan`](28-cyclicSpan.md) | abbrev | 576–587 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `self_mem_cyclicSpan`, `apply_mem_cyclicSpan`](29-self_mem_cyclicSpan-and-1-more.md) | theorems | 590–599 | — | — | ⬜ | *not described yet* |
| 30 | [`compactMean_mem_cyclicSpan`](30-compactMean_mem_cyclicSpan.md) | lemma | 602–614 | — | — | ⬜ | *not described yet* |
| 31 | [Short definitions: `smoothVectors`, `smoothVectorRep`, `instance : IsSmoothRep (smoothVectorRep ρ)`, `iwahoriDoubleCoset`](31-smoothVectors-and-3-more.md) | definitions | 617–676 | — | — | ⬜ | *not described yet* |
| 32 | [`diagGL_mem_proIwahori`](32-diagGL_mem_proIwahori.md) | lemma | 679–697 | — | — | ⬜ | *not described yet* |
| 33 | [`map_mem_proIwahori_iff_of_isEquiv`](33-map_mem_proIwahori_iff_of_isEquiv.md) | lemma | 700–705 | — | — | ⬜ | *not described yet* |
| 34 | [`eventually_v_mul_pow_le_one`](34-eventually_v_mul_pow_le_one.md) | lemma | 708–718 | — | — | ⬜ | *not described yet* |
| 35 | [`eventually_pow_mul_mem_dominantTorus`](35-eventually_pow_mul_mem_dominantTorus.md) | lemma | 721–727 | — | — | ⬜ | *not described yet* |
| 36 | [Short definitions: `conjProIwahori`, `twistedConj`](36-conjProIwahori-and-1-more.md) | definitions | 730–740 | — | — | ⬜ | *not described yet* |
| 37 | [`map_mem_conjProIwahori_iff`](37-map_mem_conjProIwahori_iff.md) | lemma | 743–750 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_twistedConj_mem_conjProIwahori`](38-exists_twistedConj_mem_conjProIwahori.md) | lemma | 753–815 | — | — | ⬜ | *not described yet* |
| 39 | [`isDiag_of_forall_mem_conjProIwahori`](39-isDiag_of_forall_mem_conjProIwahori.md) | lemma | 818–835 | — | — | ⬜ | *not described yet* |
| 40 | [`exists_inv_mul_mul_map_eq_diagGL_mul`](40-exists_inv_mul_mul_map_eq_diagGL_mul.md) | lemma | 838–883 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Hecke/ClassSums.lean`](../../../Adelic/Hecke/ClassSums.lean/README.md) · [`src/Lib/General/LinearAlgebra/HermiteForm.lean`](../../../General/LinearAlgebra/HermiteForm.lean/README.md)

**Used by files:** [`src/Lib/LocalGL/Iwahori/QuadraticRelation.lean`](../QuadraticRelation.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeGL.lean`](../../../Weil/Unramified/HeckeGL.lean/README.md)
<!-- /frag:index -->
