<!-- frag:readme file src/New/UpperBound/Divisibility/MarkedPrimes.lean -->
# `src/New/UpperBound/Divisibility/MarkedPrimes.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 615 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [MarkedPrimes.lean](../../../../../../src/New/UpperBound/Divisibility/MarkedPrimes.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [`inducedPlace`](02-inducedPlace.md) | def | 54–56 | — | — | ⬜ | *not described yet* |
| 3 | [`IsMarked`](03-IsMarked.md) | structure | 59–69 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `IsFullMark`, `integralSourceForms`, `placesInducing`, `placesInducingConj`, `heckeScalingExponent`](04-IsFullMark-and-4-more.md) | definitions | 72–99 | — | — | ⬜ | *not described yet* |
| 5 | [`sum_heckeScalingExponent`](05-sum_heckeScalingExponent.md) | lemma | 102–111 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IsExceptional.chiK_eq_neg_one`, `IsExceptional.odd_o₀`, `ceilLogLifts_le_towerExp`, `ceilLogLifts_le_l₀`](06-IsExceptional.chiK_eq_neg_one-and-3-more.md) | theorems | 114–145 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : D.HasLogUpper (D.ceilLogLifts p) (Real.log D.log…`](07-instance-D.HasLogUpper-D.ceilLogLifts-p-Real.log-D.log.md) | instance | 148–151 | — | — | ⬜ | *not described yet* |
| 8 | [`two_pow_dvd_right_of_dvd_mul`](08-two_pow_dvd_right_of_dvd_mul.md) | lemma | 154–160 | — | — | ⬜ | *not described yet* |
| 9 | [`IsExceptional.m_dvd_orderOf`](09-IsExceptional.m_dvd_orderOf.md) | lemma | 163–188 | — | — | ⬜ | *not described yet* |
| 10 | [`IsExceptional.q_eq_pow_orderOf`](10-IsExceptional.q_eq_pow_orderOf.md) | lemma | 191–197 | — | — | ⬜ | *not described yet* |
| 11 | [`IsExceptional.star_ne`](11-IsExceptional.star_ne.md) | lemma | 200–213 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `IsSmallNonsplit.not_dvd_M_mul_N`, `p_mem_inducedPlace`, `inducedPlace_mul`, `inducedPlace_neg_pow_mul_of_odd`](12-IsSmallNonsplit.not_dvd_M_mul_N-and-3-more.md) | theorems | 216–248 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_isFullMark`](13-exists_isFullMark.md) | lemma | 251–275 | — | — | ⬜ | *not described yet* |
| 14 | [`inducedPlace_eq_or_star_iff`](14-inducedPlace_eq_or_star_iff.md) | lemma | 278–293 | — | — | ⬜ | *not described yet* |
| 15 | [`HasExceptionalOrbits`](15-HasExceptionalOrbits.md) | structure | 296–320 | — | — | ⬜ | *not described yet* |
| 16 | [`IsExceptional.hasExceptionalOrbits`](16-IsExceptional.hasExceptionalOrbits.md) | theorem | 323–340 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `IsMarked.card_le`, `IsMarked.not_dvd_M_mul_N`, `IsMarked.inducedPlace_placeOfInt_neg_mul`, `IsMarked.neg_pow_mul_mem_placesInducing_iff`, `IsMarked.neg_pow_mul_mem_placesInducingConj_iff`](17-IsMarked.card_le-and-4-more.md) | theorems | 343–378 | — | — | ⬜ | *not described yet* |
| 18 | [`IsMarked.notMem_bPlaces`](18-IsMarked.notMem_bPlaces.md) | lemma | 381–405 | — | — | ⬜ | *not described yet* |
| 19 | [`IsMarked.cast_weight_eq`](19-IsMarked.cast_weight_eq.md) | lemma | 408–413 | — | — | ⬜ | *not described yet* |
| 20 | [`IsMarked.sum_inducedPlace_eq_sum_star`](20-IsMarked.sum_inducedPlace_eq_sum_star.md) | lemma | 416–434 | — | — | ⬜ | *not described yet* |
| 21 | [`IsMarked.sum_placesInducing_eq_sum_placesInducingConj`](21-IsMarked.sum_placesInducing_eq_sum_placesInducingConj.md) | lemma | 437–459 | — | — | ⬜ | *not described yet* |
| 22 | [`IsMarked.sum_inducedPlace_sub_star_eq_zero`](22-IsMarked.sum_inducedPlace_sub_star_eq_zero.md) | lemma | 462–471 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `IsMarked.natCast_mem_asIdeal`, `IsMarked.valuation_natCast_eq_exp_neg_one`, `IsMarked.isSplit`](23-IsMarked.natCast_mem_asIdeal-and-2-more.md) | theorems | 474–494 | — | — | ⬜ | *not described yet* |
| 24 | [`IsMarked.maxCompactAt_le_levelX`](24-IsMarked.maxCompactAt_le_levelX.md) | lemma | 497–517 | — | — | ⬜ | *not described yet* |
| 25 | [`IsMarked.scaledHeckeOperator`](25-IsMarked.scaledHeckeOperator.md) | def | 520–533 | — | — | ⬜ | *not described yet* |
| 26 | [`IsFullMark.collisionSum_placesInducing_eq_zero`](26-IsFullMark.collisionSum_placesInducing_eq_zero.md) | lemma | 536–558 | — | — | ⬜ | *not described yet* |
| 27 | [`IsMarked.card_mul_transferExponent_add_sum_lowColumns_le`](27-IsMarked.card_mul_transferExponent_add_sum_lowColumns_le.md) | lemma | 561–615 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/Divisibility/JetExponent.lean`](../JetExponent.lean/README.md)

**Used by files:** [`src/New/UpperBound/Divisibility/ChainValuation.lean`](../ChainValuation.lean/README.md) · [`src/New/UpperBound/Divisibility/HeckeEdges.lean`](../HeckeEdges.lean/README.md) · [`src/New/UpperBound/Divisibility/SetupAtLevel.lean`](../SetupAtLevel.lean/README.md) · [`src/New/UpperBound/Objects/CharactersAtLevel.lean`](../../Objects/CharactersAtLevel.lean/README.md)
<!-- /frag:index -->
