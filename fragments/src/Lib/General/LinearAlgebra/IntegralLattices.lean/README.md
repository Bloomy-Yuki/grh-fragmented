<!-- frag:readme file src/Lib/General/LinearAlgebra/IntegralLattices.lean -->
# `src/Lib/General/LinearAlgebra/IntegralLattices.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 921 · **Fragments:** 41 · **Reviewed:** 0/41 · **Source:** [IntegralLattices.lean](../../../../../../src/Lib/General/LinearAlgebra/IntegralLattices.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_generalized_inverse`](02-New.exists_generalized_inverse.md) | lemma | 70–78 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Filling.exists_mul_eq_of_col_mem_range`](03-New.Filling.exists_mul_eq_of_col_mem_range.md) | lemma | 81–86 | — | — | ⬜ | *not described yet* |
| 4 | [`New.exists_mul_add_mul_eq_one`](04-New.exists_mul_add_mul_eq_one.md) | lemma | 89–107 | — | — | ⬜ | *not described yet* |
| 5 | [`IsValuationPair`](05-IsValuationPair.md) | abbrev | 110–123 | — | — | ⬜ | *not described yet* |
| 6 | [`isValuationPair_valuationSubring`](06-isValuationPair_valuationSubring.md) | lemma | 126–139 | — | — | ⬜ | *not described yet* |
| 7 | [`IsValuationPair.top`](07-IsValuationPair.top.md) | lemma | 142–144 | — | — | ⬜ | *not described yet* |
| 8 | [`cutGL`](08-cutGL.md) | def | 147–152 | — | — | ⬜ | *not described yet* |
| 9 | [`val_mul_cutGL_inv_mul`](09-val_mul_cutGL_inv_mul.md) | lemma | 155–161 | — | — | ⬜ | *not described yet* |
| 10 | [`U.cutAt`](10-U.cutAt.md) | def | 164–171 | — | — | ⬜ | *not described yet* |
| 11 | [`New.IsValuationPair.directed_span_pivot`](11-New.IsValuationPair.directed_span_pivot.md) | lemma | 174–205 | — | — | ⬜ | *not described yet* |
| 12 | [`New.IsValuationPair.exists_pivot_dvd`](12-New.IsValuationPair.exists_pivot_dvd.md) | lemma | 208–230 | — | — | ⬜ | *not described yet* |
| 13 | [`New.exists_eq_mul_diagonal_mul_of_pivot_dvd`](13-New.exists_eq_mul_diagonal_mul_of_pivot_dvd.md) | lemma | 233–271 | — | — | ⬜ | *not described yet* |
| 14 | [`New.IsValuationPair.smith_normal_form`](14-New.IsValuationPair.smith_normal_form.md) | lemma | 274–300 | — | — | ⬜ | *not described yet* |
| 15 | [`invTransposeGL`](15-invTransposeGL.md) | def | 303–320 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `transposeGL_mem_intGL_iff`, `invTransposeGL_apply`, `invTransposeGL_mem_intGL`](16-transposeGL_mem_intGL_iff-and-2-more.md) | theorems | 323–333 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_invTransposeGL_inv_eq`](17-exists_invTransposeGL_inv_eq.md) | lemma | 336–347 | — | — | ⬜ | *not described yet* |
| 18 | [`IsHeckeFunction.heckeFun_adjoint`](18-IsHeckeFunction.heckeFun_adjoint.md) | lemma | 350–399 | — | — | ⬜ | *not described yet* |
| 19 | [`IsHeckeFunction.apply_invTransposeGL_inv`](19-IsHeckeFunction.apply_invTransposeGL_inv.md) | lemma | 402–409 | — | — | ⬜ | *not described yet* |
| 20 | [`IsHeckeFunction.heckeFun_heckeFun_eq_finsum`](20-IsHeckeFunction.heckeFun_heckeFun_eq_finsum.md) | lemma | 412–427 | — | — | ⬜ | *not described yet* |
| 21 | [`IsHeckeFunction.heckeFun_comm`](21-IsHeckeFunction.heckeFun_comm.md) | lemma | 430–470 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `intVectors`, `IsIntMatrix`, `submoduleIndex`](22-intVectors-and-2-more.md) | definitions | 473–504 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `IsIntMatrix.add`, `IsIntMatrix.sub`, `IsIntMatrix.smul`, `IsIntMatrix.transpose`, `IsIntMatrix.one`, `Filling.mem_span_unit_iff`, `IsIntMatrix.mulVec`, `IsIntMatrix.mul`](23-IsIntMatrix.add-and-7-more.md) | theorems | 507–542 | — | — | ⬜ | *not described yet* |
| 24 | [`IsStarStable`](24-IsStarStable.md) | class | 545–550 | — | — | ⬜ | *not described yet* |
| 25 | [`IsAdelic`](25-IsAdelic.md) | class | 553–567 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `denomIndex`, `colLattice`, `preimageLattice`](26-denomIndex-and-2-more.md) | definitions | 570–581 | — | — | ⬜ | *not described yet* |
| 27 | [`unitaryLevel`](27-unitaryLevel.md) | def | 584–593 | — | — | ⬜ | *not described yet* |
| 28 | [`IsUnimodular`](28-IsUnimodular.md) | def | 596–597 | — | — | ⬜ | *not described yet* |
| 29 | [`Floors.IsHermitianUnit`](29-Floors.IsHermitianUnit.md) | class | 600–609 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `_root_.Membership.mem.isIntMatrix`, `_root_.Membership.mem.isIntMatrix_inv`, `mulVec_mem_intVectors_iff`, `IsIntMatrix.conjTranspose`, `mem_unitaryLevel_def`](30-_root_.Membership.mem.isIntMatrix-and-4-more.md) | theorems | 612–660 | — | — | ⬜ | *not described yet* |
| 31 | [`conj_mem_unitaryLevel`](31-conj_mem_unitaryLevel.md) | lemma | 663–672 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `mem_besselU`, `IsIntMatrix.neg`, `splitGram_mul_splitGram_eq_one`, `IsIntMatrix.isInt_splitGram`, `unitaryLevel_one`, `isIntMatrix`, `isUnit_det_and_isIntMatrix_inv`](32-mem_besselU-and-6-more.md) | theorems | 675–733 | — | — | ⬜ | *not described yet* |
| 33 | [`mem_unitaryLevel`](33-mem_unitaryLevel.md) | lemma | 736–751 | — | — | ⬜ | *not described yet* |
| 34 | [`splitGram`](34-splitGram.md) | lemma | 754–772 | — | — | ⬜ | *not described yet* |
| 35 | [`liftIntegralFn`](35-liftIntegralFn.md) | def | 775–798 | — | — | ⬜ | *not described yet* |
| 36 | [Short theorems: `liftIntegralFn_map_subtype`, `liftIntegralFn_of_not_isIntMatrix`, `isOpen_intVectors`](36-liftIntegralFn_map_subtype-and-2-more.md) | theorems | 801–818 | — | — | ⬜ | *not described yet* |
| 37 | [`colLattice_le`](37-colLattice_le.md) | lemma | 821–829 | — | — | ⬜ | *not described yet* |
| 38 | [`IsIntMatrix.of_intGL_mul_mul`](38-IsIntMatrix.of_intGL_mul_mul.md) | lemma | 832–840 | — | — | ⬜ | *not described yet* |
| 39 | [`liftIntegralFn_mul`](39-liftIntegralFn_mul.md) | lemma | 843–858 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `single_mem_intVectors`, `col_mem_colLattice`](40-single_mem_intVectors-and-1-more.md) | theorems | 861–871 | — | — | ⬜ | *not described yet* |
| 41 | [`New.exists_mulVec_eq_of_annihilator`](41-New.exists_mulVec_eq_of_annihilator.md) | lemma | 874–921 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Hecke/Basic.lean`](../../../Adelic/Hecke/Basic.lean/README.md) · [`src/Lib/General/Groups/BesselGroups.lean`](../../Groups/BesselGroups.lean/README.md)

**Used by files:** [`src/Lib/General/Measure/HaarModulus.lean`](../../Measure/HaarModulus.lean/README.md) · [`src/New/Spanning/SecondMoment/PositiveType.lean`](../../../../New/Spanning/SecondMoment/PositiveType.lean/README.md)
<!-- /frag:index -->
