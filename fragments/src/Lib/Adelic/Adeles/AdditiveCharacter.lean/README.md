<!-- frag:readme file src/Lib/Adelic/Adeles/AdditiveCharacter.lean -->
# `src/Lib/Adelic/Adeles/AdditiveCharacter.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 547 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [AdditiveCharacter.lean](../../../../../../src/Lib/Adelic/Adeles/AdditiveCharacter.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_fundDomain_prod`](02-New.exists_fundDomain_prod.md) | lemma | 59–106 | — | — | ⬜ | *not described yet* |
| 3 | [`fourierChar_eq_one_iff`](03-fourierChar_eq_one_iff.md) | lemma | 109–128 | — | — | ⬜ | *not described yet* |
| 4 | [`volÔ`](04-volO.md) | def | 131–134 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `mk_algebraMap_surjective`, `fourierChar_trace_eq_one`](05-mk_algebraMap_surjective-and-1-more.md) | theorems | 137–147 | — | — | ⬜ | *not described yet* |
| 6 | [`ψf`](06-f.md) | def | 150–161 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `stdAddChar`, `instance : PolishSpace (U J)`, `instance : LocallyCompactSpace (U J)`, `instance : MeasureSpace (LocField w)`, `instance : IsAddHaarMeasure (volume (α`](07-stdAddChar-and-4-more.md) | definitions | 164–189 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `volume_LocInt`, `volÔ_ne_zero`](08-volume_LocInt-and-1-more.md) | theorems | 192–198 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `instance : MeasureSpace (𝔸f E)`, `instance : IsAddHaarMeasure (volume (α`](09-instance-MeasureSpace-Af-E-and-1-more.md) | definitions | 201–206 | — | — | ⬜ | *not described yet* |
| 10 | [`volume_Ô`](10-volume_O.md) | lemma | 209–217 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `ψf_coe`, `ψf_eq_one_of_mem`](11-f_coe-and-1-more.md) | theorems | 220–233 | — | — | ⬜ | *not described yet* |
| 12 | [`instance : SigmaFinite (volume (α`](12-instance-SigmaFinite-volume.md) | instance | 236–236 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `instance : SigmaFinite (volume (α`, `isAddHaarMeasure_𝔸`](13-instance-SigmaFinite-volume-and-1-more.md) | definitions | 239–255 | — | — | ⬜ | *not described yet* |
| 14 | [`Φ_mk_eq_or_star_eq`](14-_mk_eq_or_star_eq.md) | lemma | 258–270 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `ratAdeles`, `ratVectors`, `ratMatrices`, `HasFundDomain`, `IsCovolOneLattice`](15-ratAdeles-and-4-more.md) | definitions | 273–305 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `mem_ratVectors`, `mem_ratMatrices`, `toAdele_half_add_half`, `toAdele_inv_mul_cancel`](16-mem_ratVectors-and-3-more.md) | theorems | 308–326 | — | — | ⬜ | *not described yet* |
| 17 | [`HasFundDomain.pi`](17-HasFundDomain.pi.md) | lemma | 329–346 | — | — | ⬜ | *not described yet* |
| 18 | [`HasFundDomain.isCovolOneLattice`](18-HasFundDomain.isCovolOneLattice.md) | lemma | 349–389 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_mixedEquiv`](19-exists_mixedEquiv.md) | lemma | 392–426 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_hasFundDomain`](20-exists_hasFundDomain.md) | lemma | 429–460 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_hasFundDomain_toAdele`](21-exists_hasFundDomain_toAdele.md) | lemma | 463–472 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `isCovolOneLattice_ratAdeles`, `isCovolOneLattice_ratVectors`, `isCovolOneLattice_ratMatrices`](22-isCovolOneLattice_ratAdeles-and-2-more.md) | definitions | 475–494 | — | — | ⬜ | *not described yet* |
| 23 | [`finite_preimage_of_discreteTopology_range`](23-finite_preimage_of_discreteTopology_range.md) | lemma | 497–504 | — | — | ⬜ | *not described yet* |
| 24 | [`IsCovolOneLattice.finite_preimage`](24-IsCovolOneLattice.finite_preimage.md) | lemma | 507–513 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `finite_setOf_toAdele_mem`, `isCovolOneLattice_ratVectors.finite_preimage`, `finite_setOf_map_toAdele_mem`](25-finite_setOf_toAdele_mem-and-2-more.md) | theorems | 516–536 | — | — | ⬜ | *not described yet* |
| 26 | [`instance : IsClosed (X`](26-instance-IsClosed-X.md) | instance | 539–547 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/Basic.lean`](../Basic.lean/README.md) · [`src/Lib/Adelic/QuotientMeasure/Basic.lean`](../../QuotientMeasure/Basic.lean/README.md) · [`src/Lib/General/Groups/CongruenceSubgroups.lean`](../../../General/Groups/CongruenceSubgroups.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Unitary/Defs.lean`](../../Unitary/Defs.lean/README.md) · [`src/Lib/General/NumberTheory/EmbeddingsAndDifferent.lean`](../../../General/NumberTheory/EmbeddingsAndDifferent.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean`](../../../Shimura/ComplexTheta/AppellHumbertData.lean/README.md) · [`src/Lib/SiegelWeil/Tower/PrincipalIdeles.lean`](../../../SiegelWeil/Tower/PrincipalIdeles.lean/README.md)
<!-- /frag:index -->
