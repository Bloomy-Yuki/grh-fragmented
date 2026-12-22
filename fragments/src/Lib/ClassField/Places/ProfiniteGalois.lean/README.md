<!-- frag:readme file src/Lib/ClassField/Places/ProfiniteGalois.lean -->
# `src/Lib/ClassField/Places/ProfiniteGalois.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 304 · **Fragments:** 15 · **Reviewed:** 0/15 · **Source:** [ProfiniteGalois.lean](../../../../../../src/Lib/ClassField/Places/ProfiniteGalois.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–36 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance {K : Type*} [Field K] [CharZero K] [Algebra K Ω] :…`, `Ω.fieldEmb`, `instance (U : OpenSubgroup Γ) : Fact (IsOpen (X`, `instance [IsGalois K Ω] : IsProGalois Gal(Ω/K) K Ω`, `instance [ContinuousMul Γ] : IsClosed (X`, `instance [CompactSpace Γ] : CompactSpace H`, `instance : @IsProGalois H (fixedFieldOf H) Ω _ _ _ inferIns…`](02-instance-K-Type-Field-K-CharZero-K-Algebra-K-and-6-more.md) | definitions | 39–82 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `isLocallyConstant_smul`, `isClosed_setOf_smul`](03-isLocallyConstant_smul-and-1-more.md) | theorems | 85–102 | — | — | ⬜ | *not described yet* |
| 4 | [`continuous_of_equivariant_emb`](04-continuous_of_equivariant_emb.md) | lemma | 105–120 | — | — | ⬜ | *not described yet* |
| 5 | [`toAlgAut_surjective`](05-toAlgAut_surjective.md) | lemma | 123–135 | — | — | ⬜ | *not described yet* |
| 6 | [`DiscreteUnits.ofBase_bijective`](06-DiscreteUnits.ofBase_bijective.md) | lemma | 138–147 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_apply_smul_eq_of_comp_algebraMap_eq`](07-exists_apply_smul_eq_of_comp_algebraMap_eq.md) | lemma | 150–160 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_galois_restrict`](08-exists_galois_restrict.md) | lemma | 163–180 | — | — | ⬜ | *not described yet* |
| 9 | [`isClosedEmbedding_of_smul_eq_smul`](09-isClosedEmbedding_of_smul_eq_smul.md) | lemma | 183–197 | — | — | ⬜ | *not described yet* |
| 10 | [`range_eq_fixingSubgroup_of_smul_eq_smul`](10-range_eq_fixingSubgroup_of_smul_eq_smul.md) | lemma | 200–216 | — | — | ⬜ | *not described yet* |
| 11 | [`index_range_eq_finrank_of_smul_eq_smul`](11-index_range_eq_finrank_of_smul_eq_smul.md) | lemma | 219–229 | — | — | ⬜ | *not described yet* |
| 12 | [`isClosedEmbedding_galois_restrict`](12-isClosedEmbedding_galois_restrict.md) | lemma | 232–241 | — | — | ⬜ | *not described yet* |
| 13 | [`isOpenEmbedding_galois_restrict`](13-isOpenEmbedding_galois_restrict.md) | lemma | 244–253 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `fixedFieldOf_fixingSubgroup`, `eq_fixingSubgroup_of_isProGalois`, `fixingSubgroup_fixedFieldOf`, `finrank_fixedFieldOf`](14-fixedFieldOf_fixingSubgroup-and-3-more.md) | theorems | 256–291 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `finiteDimensional_fixedFieldOf`, `instance [NumberField K] : NumberField (fixedFieldOf U)`](15-finiteDimensional_fixedFieldOf-and-1-more.md) | definitions | 294–304 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean`](../../GaloisCohomology/ContinuousCocycles.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Places/DecompositionCyclotomic.lean`](../DecompositionCyclotomic.lean/README.md) · [`src/Lib/ClassField/Places/ValuationSubrings.lean`](../ValuationSubrings.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/AxTheorem.lean`](../../../PadicHodge/PeriodRings/AxTheorem.lean/README.md)
<!-- /frag:index -->
