<!-- frag:readme file src/New/Derivatives/Field/ChosenPlaces.lean -->
# `src/New/Derivatives/Field/ChosenPlaces.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 499 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [ChosenPlaces.lean](../../../../../../src/New/Derivatives/Field/ChosenPlaces.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `piM`, `IsChosen`, `ChosenPlace`](02-piM-and-2-more.md) | definitions | 63–81 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `piM_mul_star`, `piMBar_ne_zero`, `piM_ne_zero`](03-piM_mul_star-and-2-more.md) | theorems | 84–97 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_piM_mul_star_eq_levelPrime_mul_coprime`](04-exists_piM_mul_star_eq_levelPrime_mul_coprime.md) | lemma | 100–112 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `exists_levelPrime_mem_of_isChosen`, `isChosen_iff`, `q_eq_levelPrime`, `finite_isChosen`](05-exists_levelPrime_mem_of_isChosen-and-3-more.md) | theorems | 115–142 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_mulChar_orderOf_eq_sq_of_isChosen`](06-exists_mulChar_orderOf_eq_sq_of_isChosen.md) | lemma | 145–159 | — | — | ⬜ | *not described yet* |
| 7 | [`chiMLocalRoot`](07-chiMLocalRoot.md) | def | 162–164 | — | — | ⬜ | *not described yet* |
| 8 | [`orderOf_chiMLocalRoot`](08-orderOf_chiMLocalRoot.md) | lemma | 167–169 | — | — | ⬜ | *not described yet* |
| 9 | [`chiMLocal`](09-chiMLocal.md) | def | 172–176 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `chiMLocal_of_isChosen`, `orderOf_chiMLocal`, `chiMLocal_eq_one_of_not_isChosen`](10-chiMLocal_of_isChosen-and-2-more.md) | theorems | 179–191 | — | — | ⬜ | *not described yet* |
| 11 | [`chiMLocal_apply_eq_one_of_pow_q₁_eq_one`](11-chiMLocal_apply_eq_one_of_pow_q1_eq_one.md) | lemma | 194–210 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `chiMLocal_zpow_mul_pow_eq_one`, `exists_zeta_pow_eq_of_isIntegral`](12-chiMLocal_zpow_mul_pow_eq_one-and-1-more.md) | theorems | 213–231 | — | — | ⬜ | *not described yet* |
| 13 | [`prod_phi_zeta_pow_pow_liftWeight_zero_eq_one`](13-prod_phi_zeta_pow_pow_liftWeight_zero_eq_one.md) | lemma | 234–250 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_char_hasWeight`](14-exists_char_hasWeight.md) | lemma | 253–281 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `chiZero`, `chiM`](15-chiZero-and-1-more.md) | definitions | 284–291 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `chiZero_hasWeight`, `chiM_hasWeight`](16-chiZero_hasWeight-and-1-more.md) | theorems | 294–300 | — | — | ⬜ | *not described yet* |
| 17 | [`CriticalPair`](17-CriticalPair.md) | structure | 303–327 | — | — | ⬜ | *not described yet* |
| 18 | [`New.Data.finite_criticalPair`](18-New.Data.finite_criticalPair.md) | instance | 330–375 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_abs_log_le_and_apply_deltaE_eq`](19-exists_abs_log_le_and_apply_deltaE_eq.md) | lemma | 378–419 | — | — | ⬜ | *not described yet* |
| 20 | [`abs_log_deltaE_sub_log_rootDiscr_le`](20-abs_log_deltaE_sub_log_rootDiscr_le.md) | theorem | 422–449 | — | — | ⬜ | *not described yet* |
| 21 | [`hasLogBound_deltaE`](21-hasLogBound_deltaE.md) | instance | 452–471 | — | — | ⬜ | *not described yet* |
| 22 | [`rootDisc_mem_Icc`](22-rootDisc_mem_Icc.md) | lemma | 474–488 | — | — | ⬜ | *not described yet* |
| 23 | [`hasLogBound_rootDisc`](23-hasLogBound_rootDisc.md) | instance | 491–499 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Reduction/Data/Magnitudes.lean`](../../../Reduction/Data/Magnitudes.lean/README.md)

**Used by files:** [`src/New/Derivatives/Vacuum/ShortVectors.lean`](../../Vacuum/ShortVectors.lean/README.md) · [`src/New/Reduction/Data/LevelAndTwists.lean`](../../../Reduction/Data/LevelAndTwists.lean/README.md)
<!-- /frag:index -->
