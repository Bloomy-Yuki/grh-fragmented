<!-- frag:readme file src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean -->
# `src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 724 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [VacuumCoefficients.lean](../../../../../../src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `finMultiplier_mul_mul_of_mem_stdLevel`, `finMultiplier_mul_of_forall_atPlace_eq_one_or`](02-finMultiplier_mul_mul_of_mem_stdLevel-and-1-more.md) | theorems | 58–74 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `vacuumCoeff`, `cosetRep`](03-vacuumCoeff-and-1-more.md) | definitions | 77–88 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `mk_cosetRep`, `isOpen_coe_localLevel`, `countable_quotient_localLevel`](04-mk_cosetRep-and-2-more.md) | theorems | 91–108 | — | — | ⬜ | *not described yet* |
| 5 | [`IsUnramifiedOn`](05-IsUnramifiedOn.md) | def | 111–115 | — | — | ⬜ | *not described yet* |
| 6 | [`_root_.New.AutChar.HasWeight.isUnramifiedOn`](06-_root_.New.AutChar.HasWeight.isUnramifiedOn.md) | lemma | 118–125 | — | — | ⬜ | *not described yet* |
| 7 | [`vacuumCoeff_mul_mul_of_mem`](07-vacuumCoeff_mul_mul_of_mem.md) | lemma | 128–136 | — | — | ⬜ | *not described yet* |
| 8 | [`vacuumCoeff_eq_one_of_mem`](08-vacuumCoeff_eq_one_of_mem.md) | lemma | 139–144 | — | — | ⬜ | *not described yet* |
| 9 | [`vacuumCoeff_mul_of_atPlace`](09-vacuumCoeff_mul_of_atPlace.md) | lemma | 147–156 | — | — | ⬜ | *not described yet* |
| 10 | [`rallisSeries`](10-rallisSeries.md) | def | 159–167 | — | — | ⬜ | *not described yet* |
| 11 | [`mk_eq_mk_iff_of_supportedOn`](11-mk_eq_mk_iff_of_supportedOn.md) | lemma | 170–177 | — | — | ⬜ | *not described yet* |
| 12 | [`inv_mul_cosetRep_mem`](12-inv_mul_cosetRep_mem.md) | lemma | 180–185 | — | — | ⬜ | *not described yet* |
| 13 | [`vacuumCoeff_mul_apply_cosetRep`](13-vacuumCoeff_mul_apply_cosetRep.md) | lemma | 188–206 | — | — | ⬜ | *not described yet* |
| 14 | [`norm_vacuumCoeff`](14-norm_vacuumCoeff.md) | lemma | 209–213 | — | — | ⬜ | *not described yet* |
| 15 | [`finMultiplier_cosetRep_mk`](15-finMultiplier_cosetRep_mk.md) | lemma | 216–224 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_vacuumCoeff_cosetRep_one`](16-norm_vacuumCoeff_cosetRep_one.md) | lemma | 227–231 | — | — | ⬜ | *not described yet* |
| 17 | [`_root_.New.tsum_ite_lt_succ_le_of_walk`](17-_root_.New.tsum_ite_lt_succ_le_of_walk.md) | lemma | 234–276 | — | — | ⬜ | *not described yet* |
| 18 | [`_root_.New.tsum_le_of_walk`](18-_root_.New.tsum_le_of_walk.md) | lemma | 279–305 | — | — | ⬜ | *not described yet* |
| 19 | [`supportedOn_le_trivialOn_right`](19-supportedOn_le_trivialOn_right.md) | lemma | 308–321 | — | — | ⬜ | *not described yet* |
| 20 | [`supportedOn_le_trivialOn_left`](20-supportedOn_le_trivialOn_left.md) | lemma | 324–330 | — | — | ⬜ | *not described yet* |
| 21 | [`mk_mul_eq_mk_iff`](21-mk_mul_eq_mk_iff.md) | lemma | 333–351 | — | — | ⬜ | *not described yet* |
| 22 | [`bijective_mk_cosetRep_mul`](22-bijective_mk_cosetRep_mul.md) | lemma | 354–369 | — | — | ⬜ | *not described yet* |
| 23 | [`vacuumCoeff_mul_of_disjoint`](23-vacuumCoeff_mul_of_disjoint.md) | lemma | 372–382 | — | — | ⬜ | *not described yet* |
| 24 | [`summable_norm_vacuumCoeff_union`](24-summable_norm_vacuumCoeff_union.md) | lemma | 385–410 | — | — | ⬜ | *not described yet* |
| 25 | [`_root_.New.FinPlace.four_le_q`](25-_root_.New.FinPlace.four_le_q.md) | lemma | 413–443 | — | — | ⬜ | *not described yet* |
| 26 | [`NeighbourStep`](26-NeighbourStep.md) | abbrev | 446–452 | — | — | ⬜ | *not described yet* |
| 27 | [`stepWeight`](27-stepWeight.md) | def | 455–460 | — | — | ⬜ | *not described yet* |
| 28 | [`stepWeight_nonneg`](28-stepWeight_nonneg.md) | lemma | 463–466 | — | — | ⬜ | *not described yet* |
| 29 | [`stepWeight_le_card_div`](29-stepWeight_le_card_div.md) | lemma | 469–495 | — | — | ⬜ | *not described yet* |
| 30 | [`stepWeight_le_of_isSplit`](30-stepWeight_le_of_isSplit.md) | lemma | 498–510 | — | — | ⬜ | *not described yet* |
| 31 | [`stepWeight_le`](31-stepWeight_le.md) | lemma | 513–525 | — | — | ⬜ | *not described yet* |
| 32 | [`tsum_stepWeight_conjClosure_singleton_le`](32-tsum_stepWeight_conjClosure_singleton_le.md) | lemma | 528–553 | — | — | ⬜ | *not described yet* |
| 33 | [`stepWeight_le_two_mul_inv`](33-stepWeight_le_two_mul_inv.md) | lemma | 556–562 | — | — | ⬜ | *not described yet* |
| 34 | [`stepWeight_le_two_mul_rpow_of_isSplit`](34-stepWeight_le_two_mul_rpow_of_isSplit.md) | lemma | 565–579 | — | — | ⬜ | *not described yet* |
| 35 | [`stepWeight_le_two_mul_inv_minFac_sq`](35-stepWeight_le_two_mul_inv_minFac_sq.md) | lemma | 582–591 | — | — | ⬜ | *not described yet* |
| 36 | [`summable_stepWeight`](36-summable_stepWeight.md) | lemma | 594–611 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_steps_q_mul_norm_finMultiplier_le`](37-exists_steps_q_mul_norm_finMultiplier_le.md) | lemma | 614–661 | — | — | ⬜ | *not described yet* |
| 38 | [`norm_vacuumCoeff_le_of_mul_sq_le`](38-norm_vacuumCoeff_le_of_mul_sq_le.md) | lemma | 664–674 | — | — | ⬜ | *not described yet* |
| 39 | [`tsum_ofReal_norm_vacuumCoeff_le`](39-tsum_ofReal_norm_vacuumCoeff_le.md) | lemma | 677–724 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean`](../../../Adelic/AutomorphicForms/PAdicGauge.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/TameModulus.lean`](../../../ClassField/HeckeCharacter/TameModulus.lean/README.md) · [`src/Lib/SiegelWeil/NeighbourLattices.lean`](../../NeighbourLattices.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/RallisInner/Doubling.lean`](../../RallisInner/Doubling.lean/README.md) · [`src/Lib/SiegelWeil/UnramifiedSeries/RallisSeries.lean`](../RallisSeries.lean/README.md)

**External packages:** `Mathlib`
<!-- /frag:index -->
