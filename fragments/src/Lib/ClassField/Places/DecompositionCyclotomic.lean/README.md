<!-- frag:readme file src/Lib/ClassField/Places/DecompositionCyclotomic.lean -->
# `src/Lib/ClassField/Places/DecompositionCyclotomic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 432 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [DecompositionCyclotomic.lean](../../../../../../src/Lib/ClassField/Places/DecompositionCyclotomic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–53 | — | — | ⬜ | *not described yet* |
| 2 | [`isClosed_decompGroup`](02-isClosed_decompGroup.md) | instance | 56–62 | — | — | ⬜ | *not described yet* |
| 3 | [`decompGroup.val_smul`](03-decompGroup.val_smul.md) | lemma | 65–85 | — | — | ⬜ | *not described yet* |
| 4 | [`isClosed_inertiaGroup`](04-isClosed_inertiaGroup.md) | instance | 88–98 | — | — | ⬜ | *not described yet* |
| 5 | [`eq_of_pow_eq_one_of_val_sub_lt`](05-eq_of_pow_eq_one_of_val_sub_lt.md) | lemma | 101–141 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `eq_of_val_sub_lt_one`, `smul_eq_pow_cyclotomicCharMod`](06-eq_of_val_sub_lt_one-and-1-more.md) | theorems | 144–161 | — | — | ⬜ | *not described yet* |
| 7 | [`cyclotomicCharMod_eq_of_isPrimitiveRoot`](07-cyclotomicCharMod_eq_of_isPrimitiveRoot.md) | lemma | 164–173 | — | — | ⬜ | *not described yet* |
| 8 | [`cyclotomicCharMod_eq_iff`](08-cyclotomicCharMod_eq_iff.md) | lemma | 176–184 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `cyclotomicCharMod_eq_of_dvd`, `cyclotomicCharMod_eq_one_of_dvd`](09-cyclotomicCharMod_eq_of_dvd-and-1-more.md) | theorems | 187–199 | — | — | ⬜ | *not described yet* |
| 10 | [`cyclotomicCharMod_eq_iff_unitsRep`](10-cyclotomicCharMod_eq_iff_unitsRep.md) | lemma | 202–211 | — | — | ⬜ | *not described yet* |
| 11 | [`cyclotomicCharMod_eq_one_iff`](11-cyclotomicCharMod_eq_one_iff.md) | lemma | 214–218 | — | — | ⬜ | *not described yet* |
| 12 | [`IsFrob.cyclotomicCharMod_eq`](12-IsFrob.cyclotomicCharMod_eq.md) | lemma | 221–233 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `IsFrob.mem_ker_cyclotomicCharMod_iff`, `cyclotomicCharMod_eq_one_of_mem_inertiaGroup`, `zmod_eq_natCast_val`, `map_cyclotomicCharMod_mul`, `cyclotomicCharMod_prime_pow_eq`, `pow_dvd_cyclotomicChar_sub_iff`](13-IsFrob.mem_ker_cyclotomicCharMod_iff-and-5-more.md) | theorems | 236–281 | — | — | ⬜ | *not described yet* |
| 14 | [`map_cyclotomicChar_smul`](14-map_cyclotomicChar_smul.md) | lemma | 284–299 | — | — | ⬜ | *not described yet* |
| 15 | [`IsFrob.cyclotomicChar_eq`](15-IsFrob.cyclotomicChar_eq.md) | lemma | 302–313 | — | — | ⬜ | *not described yet* |
| 16 | [`cyclotomicChar_eq_one_of_mem_inertiaGroup`](16-cyclotomicChar_eq_one_of_mem_inertiaGroup.md) | lemma | 316–320 | — | — | ⬜ | *not described yet* |
| 17 | [`cyclotomicCharMod_eq_of_equivariant`](17-cyclotomicCharMod_eq_of_equivariant.md) | lemma | 323–339 | — | — | ⬜ | *not described yet* |
| 18 | [`cyclotomicChar_eq_of_equivariant`](18-cyclotomicChar_eq_of_equivariant.md) | lemma | 342–349 | — | — | ⬜ | *not described yet* |
| 19 | [`continuous_cyclotomicChar`](19-continuous_cyclotomicChar.md) | lemma | 352–360 | — | — | ⬜ | *not described yet* |
| 20 | [`isOpen_ker_cyclotomicCharMod`](20-isOpen_ker_cyclotomicCharMod.md) | instance | 363–371 | — | — | ⬜ | *not described yet* |
| 21 | [`rootPowHom`](21-rootPowHom.md) | def | 374–388 | — | — | ⬜ | *not described yet* |
| 22 | [`isPrimitiveRoot_rootPowHom_one`](22-isPrimitiveRoot_rootPowHom_one.md) | lemma | 391–393 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `cycloGalGroup`, `cycloField`](23-cycloGalGroup-and-1-more.md) | definitions | 396–402 | — | — | ⬜ | *not described yet* |
| 24 | [`instance : IsCyclotomicExtension {N} ℚ (cycloField N)`](24-instance-IsCyclotomicExtension-N-Q-cycloField-N.md) | instance | 405–417 | — | — | ⬜ | *not described yet* |
| 25 | [`cyclotomicCharMod_surjective`](25-cyclotomicCharMod_surjective.md) | lemma | 420–432 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/ProfiniteGalois.lean`](../ProfiniteGalois.lean/README.md) · [`src/Lib/General/Topology.lean`](../../../General/Topology.lean/README.md)

**Used by files:** [`src/Lib/ClassField/GaloisCohomology/TateIndexFormula.lean`](../../GaloisCohomology/TateIndexFormula.lean/README.md) · [`src/Lib/ClassField/Places/LocalFields.lean`](../LocalFields.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/DeRhamPeriods.lean`](../../../PadicHodge/PeriodRings/DeRhamPeriods.lean/README.md) · [`src/New/Reduction/Data/FieldsAndPlaces.lean`](../../../../New/Reduction/Data/FieldsAndPlaces.lean/README.md)
<!-- /frag:index -->
