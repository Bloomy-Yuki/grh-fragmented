<!-- frag:readme file src/Lib/General/NumberTheory/PadicLimitsValuation.lean -->
# `src/Lib/General/NumberTheory/PadicLimitsValuation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 406 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [PadicLimitsValuation.lean](../../../../../../src/Lib/General/NumberTheory/PadicLimitsValuation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports](01-imports.md) | imports | 2–4 | — | — | ⬜ | *not described yet* |
| 2 | [`New.isAlgebraic_of_norm_complexToCp_le`](02-New.isAlgebraic_of_norm_complexToCp_le.md) | lemma | 7–67 | — | — | ⬜ | *not described yet* |
| 3 | [`instance : CharP (ResidueField (valRingCp p)) p`](03-instance-CharP-ResidueField-valRingCp-p-p.md) | instance | 70–87 | — | — | ⬜ | *not described yet* |
| 4 | [`tendsto_pow_pow_of_norm_sub_one_lt`](04-tendsto_pow_pow_of_norm_sub_one_lt.md) | lemma | 90–105 | — | — | ⬜ | *not described yet* |
| 5 | [`tendsto_pow_pow_of_residue_eq`](05-tendsto_pow_pow_of_residue_eq.md) | lemma | 108–118 | — | — | ⬜ | *not described yet* |
| 6 | [`I_mul_sqrt_mem_quadInt`](06-I_mul_sqrt_mem_quadInt.md) | lemma | 121–123 | — | — | ⬜ | *not described yet* |
| 7 | [`QuadField.exists_map_eq_and_map_star_eq_pow`](07-QuadField.exists_map_eq_and_map_star_eq_pow.md) | lemma | 126–169 | — | — | ⬜ | *not described yet* |
| 8 | [`map_I_mul_sqrt_sq`](08-map_I_mul_sqrt_sq.md) | lemma | 172–176 | — | — | ⬜ | *not described yet* |
| 9 | [`normPairClosure`](09-normPairClosure.md) | def | 179–181 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_normPairClosure_of_pow_eq`](10-mem_normPairClosure_of_pow_eq.md) | lemma | 184–216 | — | — | ⬜ | *not described yet* |
| 11 | [`ellVal_le_add_iff`](11-ellVal_le_add_iff.md) | lemma | 219–253 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `ellVal_le_iff`, `Selmer.dvd_iff_ellVal_le`](12-ellVal_le_iff-and-1-more.md) | theorems | 256–265 | — | — | ⬜ | *not described yet* |
| 13 | [`ellVal_le_ellVal`](13-ellVal_le_ellVal.md) | lemma | 268–275 | — | — | ⬜ | *not described yet* |
| 14 | [`ellVal_mul_le`](14-ellVal_mul_le.md) | lemma | 278–290 | — | — | ⬜ | *not described yet* |
| 15 | [`ellVal_pow`](15-ellVal_pow.md) | lemma | 293–299 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `ellVal_natCast`, `ellVal_ell`, `isUnit_iff_norm_eq_one`](16-ellVal_natCast-and-2-more.md) | theorems | 302–318 | — | — | ⬜ | *not described yet* |
| 17 | [`uniformizer`](17-uniformizer.md) | def | 321–323 | — | — | ⬜ | *not described yet* |
| 18 | [`irreducible_uniformizer`](18-irreducible_uniformizer.md) | lemma | 326–327 | — | — | ⬜ | *not described yet* |
| 19 | [`normLength`](19-normLength.md) | def | 330–337 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `normLength_top`, `normLength_natCast`](20-normLength_top-and-1-more.md) | theorems | 340–345 | — | — | ⬜ | *not described yet* |
| 21 | [`normLength_addVal`](21-normLength_addVal.md) | lemma | 348–365 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `normLength_natCast_of_irreducible`, `normLength_natCast_mul`, `normLength_mono`, `eventually_exists_isPrimitiveRoot`](22-normLength_natCast_of_irreducible-and-3-more.md) | theorems | 368–394 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : PadicIntegerRing O ℓ`](23-instance-PadicIntegerRing-O-l.md) | instance | 397–406 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Main/SelmerModules.lean`](../../../GaloisRep/Main/SelmerModules.lean/README.md) · [`src/Lib/General/Geometry/GaloisCovers.lean`](../../Geometry/GaloisCovers.lean/README.md) · [`src/Lib/General/NumberTheory/CoefficientRings.lean`](../CoefficientRings.lean/README.md)

**Used by files:** [`src/Lib/CM/FormalGroup/PrimeNotation.lean`](../../../CM/FormalGroup/PrimeNotation.lean/README.md) · [`src/Lib/CM/Integrality/LogTheta.lean`](../../../CM/Integrality/LogTheta.lean/README.md) · [`src/Lib/GaloisRep/Pseudocharacter/Pseudorepresentations.lean`](../../../GaloisRep/Pseudocharacter/Pseudorepresentations.lean/README.md) · [`src/Lib/General/NumberTheory/GaussValuation.lean`](../GaussValuation.lean/README.md) · [`src/Lib/General/NumberTheory/LargeResidueField.lean`](../LargeResidueField.lean/README.md) · [`src/Lib/PadicHodge/Characters.lean`](../../../PadicHodge/Characters.lean/README.md) · [`src/Lib/PadicHodge/Limit/CrystallineLimit.lean`](../../../PadicHodge/Limit/CrystallineLimit.lean/README.md) · [`src/New/Congruences/FirstOrder/EvenClasses.lean`](../../../../New/Congruences/FirstOrder/EvenClasses.lean/README.md) · [`src/New/Congruences/LocalLoss/Basic.lean`](../../../../New/Congruences/LocalLoss/Basic.lean/README.md) · [`src/New/Derivatives/Divisibility/NormalForm.lean`](../../../../New/Derivatives/Divisibility/NormalForm.lean/README.md) · [`src/New/Reduction/Lattices/Heights.lean`](../../../../New/Reduction/Lattices/Heights.lean/README.md)
<!-- /frag:index -->
