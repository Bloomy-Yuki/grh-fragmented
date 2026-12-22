<!-- frag:readme file src/Lib/General/Groups/CongruenceSubgroups.lean -->
# `src/Lib/General/Groups/CongruenceSubgroups.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 554 · **Fragments:** 35 · **Reviewed:** 0/35 · **Source:** [CongruenceSubgroups.lean](../../../../../../src/Lib/General/Groups/CongruenceSubgroups.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–27 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `Finite.int_weight_induction`, `New.forall_reindex_equiv`, `New.exists_reindex_equiv`, `New.sum_reindex_equiv`, `New.prod_reindex_equiv`](02-Finite.int_weight_induction-and-4-more.md) | theorems | 30–60 | — | — | ⬜ | *not described yet* |
| 3 | [`New.reindex_equiv`](03-New.reindex_equiv.md) | lemma | 63–75 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `IsCompact.preimage_val`, `IsCompact.image_of_continuous`, `IsOpen.preimage_of_continuous`, `IsClosed.preimage_of_continuous`, `IsCompact.integrableOn`, `HasCompactSupport.integrable`, `New.DiscreteSeries.integrable_of_compactSpace`](04-IsCompact.preimage_val-and-6-more.md) | theorems | 78–126 | — | — | ⬜ | *not described yet* |
| 5 | [`instance : PolishSpace Rˣ`](05-instance-PolishSpace-Rx.md) | instance | 129–142 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `instance : MeasurableSpace (Matrix m n R)`, `instance : BorelSpace Rˣ`](06-instance-MeasurableSpace-Matrix-m-n-R-and-1-more.md) | definitions | 145–157 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `instance [Fintype m] [Fintype n] [MeasureSpace R] : Measure…`, `inclMatrix`, `signMatrix`](07-instance-Fintype-m-Fintype-n-MeasureSpace-R-Measur-and-2-more.md) | definitions | 160–182 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `signMatrix_one`, `mul_inclMatrix`, `one_map_ringHom`, `signMatrix_mul_self`](08-signMatrix_one-and-3-more.md) | theorems | 185–203 | — | — | ⬜ | *not described yet* |
| 9 | [`diagGL`](09-diagGL.md) | def | 206–209 | — | — | ⬜ | *not described yet* |
| 10 | [`coe_diagGL`](10-coe_diagGL.md) | lemma | 212–213 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `transposeGL`, `transvectionGL`, `intGL`](11-transposeGL-and-2-more.md) | definitions | 216–240 | — | — | ⬜ | *not described yet* |
| 12 | [`mem_intGL`](12-mem_intGL.md) | lemma | 243–254 | — | — | ⬜ | *not described yet* |
| 13 | [`intGL.toMatrix`](13-intGL.toMatrix.md) | def | 257–259 | — | — | ⬜ | *not described yet* |
| 14 | [`intGL.toMatrix_apply`](14-intGL.toMatrix_apply.md) | lemma | 262–266 | — | — | ⬜ | *not described yet* |
| 15 | [`intGL.map`](15-intGL.map.md) | def | 269–275 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `intGL.map_apply`, `intGL.map_eq_one`, `mem_span_singleton_iff_exists_mul`](16-intGL.map_apply-and-2-more.md) | theorems | 278–296 | — | — | ⬜ | *not described yet* |
| 17 | [`congruenceGL`](17-congruenceGL.md) | def | 299–313 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `map_conjTranspose_mul_mul`, `gram_mul`, `gram_mul_of_gram_eq`, `gram_inv_of_gram_eq`](18-map_conjTranspose_mul_mul-and-3-more.md) | theorems | 316–343 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `U`, `USign`](19-U-and-1-more.md) | definitions | 346–356 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_U`](20-mem_U.md) | lemma | 359–361 | — | — | ⬜ | *not described yet* |
| 21 | [`instance : CoeOut (U J) (Matrix n n R)`](21-instance-CoeOut-U-J-Matrix-n-n-R.md) | instance | 364–365 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `form_mul_inv_eq`, `coe_inv`, `inv_val_eq_conjTranspose`, `gram_invariant`, `form_mulVec_mulVec`](22-form_mul_inv_eq-and-4-more.md) | theorems | 368–396 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `of`, `map`](23-of-and-1-more.md) | definitions | 399–412 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_range_map`](24-mem_range_map.md) | lemma | 415–427 | — | — | ⬜ | *not described yet* |
| 25 | [`conj`](25-conj.md) | def | 430–437 | — | — | ⬜ | *not described yet* |
| 26 | [`det`](26-det.md) | def | 440–446 | — | — | ⬜ | *not described yet* |
| 27 | [`continuous_map`](27-continuous_map.md) | lemma | 449–459 | — | — | ⬜ | *not described yet* |
| 28 | [`isClosed_U`](28-isClosed_U.md) | lemma | 462–472 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `instance (J : Matrix n n R) [T2Space R] [LocallyCompactSpac…`, `instance (J : Matrix n n R) [PolishSpace R] : PolishSpace (…`](29-instance-J-Matrix-n-n-R-T2Space-R-LocallyCompactSp-and-1-more.md) | definitions | 475–479 | — | — | ⬜ | *not described yet* |
| 30 | [`isClosed_of_entries_eq_one`](30-isClosed_of_entries_eq_one.md) | lemma | 482–493 | — | — | ⬜ | *not described yet* |
| 31 | [`U.isClosedEmbedding_coe`](31-U.isClosedEmbedding_coe.md) | lemma | 496–512 | — | — | ⬜ | *not described yet* |
| 32 | [`U_one_mem_unitaryGroup`](32-U_one_mem_unitaryGroup.md) | lemma | 515–518 | — | — | ⬜ | *not described yet* |
| 33 | [`instance : CompactSpace (U (1 : Matrix n n ℂ))`](33-instance-CompactSpace-U-1-Matrix-n-n-C.md) | instance | 521–528 | — | — | ⬜ | *not described yet* |
| 34 | [Short definitions: `instance : CompactSpace (U (signMatrix (n`, `U.borelSpace`, `instance : SigmaFinite (volume (α`, `isAddHaarMeasure_pi`](34-instance-CompactSpace-U-signMatrix-n-and-3-more.md) | definitions | 531–545 | — | — | ⬜ | *not described yet* |
| 35 | [`instance : (volume (α`](35-instance-volume.md) | instance | 548–554 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Base.lean`](../../../Base.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Adeles/AdditiveCharacter.lean`](../../../Adelic/Adeles/AdditiveCharacter.lean/README.md) · [`src/Lib/Cohomology/Hodge/GrothendieckSymbol.lean`](../../../Cohomology/Hodge/GrothendieckSymbol.lean/README.md) · [`src/Lib/GLn/SchurModule/SchurMatrix.lean`](../../../GLn/SchurModule/SchurMatrix.lean/README.md) · [`src/Lib/General/Analysis/HolomorphicIntegrals.lean`](../../Analysis/HolomorphicIntegrals.lean/README.md) · [`src/Lib/General/Groups/BesselGroups.lean`](../BesselGroups.lean/README.md) · [`src/Lib/General/LinearAlgebra/Eigenvalues.lean`](../../LinearAlgebra/Eigenvalues.lean/README.md) · [`src/Lib/General/LinearAlgebra/HermitianMatrices.lean`](../../LinearAlgebra/HermitianMatrices.lean/README.md) · [`src/Lib/PadicHodge/TateSen.lean`](../../../PadicHodge/TateSen.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Basic.lean`](../../../Shimura/AbelianScheme/Basic.lean/README.md) · [`src/Lib/Weil/DualPair/Kronecker.lean`](../../../Weil/DualPair/Kronecker.lean/README.md)
<!-- /frag:index -->
