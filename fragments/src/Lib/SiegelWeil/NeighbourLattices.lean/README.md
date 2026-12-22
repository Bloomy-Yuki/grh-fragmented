<!-- frag:readme file src/Lib/SiegelWeil/NeighbourLattices.lean -->
# `src/Lib/SiegelWeil/NeighbourLattices.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 750 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [NeighbourLattices.lean](../../../../../src/Lib/SiegelWeil/NeighbourLattices.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `mem_Ô_of_eq_zero_of_ne`, `singleAdele_mem_Ô`, `singleAdele_one_mul`, `single_mem_stdLattice`, `star_dotProduct_apply`](02-mem_O-_of_eq_zero_of_ne-and-4-more.md) | theorems | 63–93 | — | — | ⬜ | *not described yet* |
| 3 | [`IsNeighbourVector`](03-IsNeighbourVector.md) | structure | 96–108 | — | — | ⬜ | *not described yet* |
| 4 | [`MapsNeighbour`](04-MapsNeighbour.md) | structure | 111–119 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `polarResidue`, `neighbourResidues`](05-polarResidue-and-1-more.md) | definitions | 122–134 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `uniformizer_mul_mem`, `polarResidue_eq_residue`](06-uniformizer_mul_mem-and-1-more.md) | theorems | 137–146 | — | — | ⬜ | *not described yet* |
| 7 | [`polarResidue_eq_zero_iff`](07-polarResidue_eq_zero_iff.md) | lemma | 149–157 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `v_add_mul_le`, `residue_eq_zero_iff_v_ne_one`, `polarResidue_add_mul`, `polarResidue_eq_mul_iff`, `polarResidue_eq_iff`](08-v_add_mul_le-and-4-more.md) | theorems | 160–196 | — | — | ⬜ | *not described yet* |
| 9 | [`card_neighbourResidues_le_one`](09-card_neighbourResidues_le_one.md) | lemma | 199–210 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_Ô_of_add_mul_mem`](10-mem_O-_of_add_mul_mem.md) | lemma | 213–223 | — | — | ⬜ | *not described yet* |
| 11 | [`polarResidue_eq_of_add_mul_eq`](11-polarResidue_eq_of_add_mul_eq.md) | lemma | 226–249 | — | — | ⬜ | *not described yet* |
| 12 | [`card_neighbourResidues_sq_le`](12-card_neighbourResidues_sq_le.md) | lemma | 252–283 | — | — | ⬜ | *not described yet* |
| 13 | [`IsNeighbourVector.polarResidue_ne_zero`](13-IsNeighbourVector.polarResidue_ne_zero.md) | lemma | 286–296 | — | — | ⬜ | *not described yet* |
| 14 | [`IsNeighbourVector.line`](14-IsNeighbourVector.line.md) | def | 299–302 | — | — | ⬜ | *not described yet* |
| 15 | [`IsNeighbourVector.smul`](15-IsNeighbourVector.smul.md) | lemma | 305–313 | — | — | ⬜ | *not described yet* |
| 16 | [`IsNeighbourVector.exists_smul_sub_mem`](16-IsNeighbourVector.exists_smul_sub_mem.md) | lemma | 316–333 | — | — | ⬜ | *not described yet* |
| 17 | [`IsNeighbourVector.star_dotProduct_sub_eq_zero_of_ne`](17-IsNeighbourVector.star_dotProduct_sub_eq_zero_of_ne.md) | lemma | 336–339 | — | — | ⬜ | *not described yet* |
| 18 | [`IsNeighbourVector.v_star_dotProduct_le`](18-IsNeighbourVector.v_star_dotProduct_le.md) | lemma | 342–353 | — | — | ⬜ | *not described yet* |
| 19 | [`IsNeighbourVector.residue_eq_of_smul_mem`](19-IsNeighbourVector.residue_eq_of_smul_mem.md) | lemma | 356–365 | — | — | ⬜ | *not described yet* |
| 20 | [`IsNeighbourVector.exists_mul_add_eq_one`](20-IsNeighbourVector.exists_mul_add_eq_one.md) | lemma | 368–398 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_quasiReflection`](21-exists_quasiReflection.md) | lemma | 401–434 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_add_star_eq`](22-exists_add_star_eq.md) | lemma | 437–460 | — | — | ⬜ | *not described yet* |
| 23 | [`IsNeighbourVector.exists_mapsNeighbour`](23-IsNeighbourVector.exists_mapsNeighbour.md) | lemma | 463–528 | — | — | ⬜ | *not described yet* |
| 24 | [`MapsNeighbour.of_smul`](24-MapsNeighbour.of_smul.md) | lemma | 531–548 | — | — | ⬜ | *not described yet* |
| 25 | [`IsNeighbourVector.polarResidue_dot_sub_mem`](25-IsNeighbourVector.polarResidue_dot_sub_mem.md) | lemma | 551–566 | — | — | ⬜ | *not described yet* |
| 26 | [`MapsNeighbour.of_polarResidue_eq`](26-MapsNeighbour.of_polarResidue_eq.md) | lemma | 569–599 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_family_mapsNeighbour`](27-exists_family_mapsNeighbour.md) | theorem | 602–647 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_isNeighbourVector_mulVec`](28-exists_isNeighbourVector_mulVec.md) | theorem | 650–689 | — | — | ⬜ | *not described yet* |
| 29 | [`q_mul_norm_finMultiplier_mul_sq_le`](29-q_mul_norm_finMultiplier_mul_sq_le.md) | theorem | 692–750 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Construction/FiniteMultiplier.lean`](../../Weil/Construction/FiniteMultiplier.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeGL.lean`](../../Weil/Unramified/HeckeGL.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean`](../UnramifiedSeries/VacuumCoefficients.lean/README.md)

**External packages:** `Mathlib`
<!-- /frag:index -->
