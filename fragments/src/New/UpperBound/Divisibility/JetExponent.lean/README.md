<!-- frag:readme file src/New/UpperBound/Divisibility/JetExponent.lean -->
# `src/New/UpperBound/Divisibility/JetExponent.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 605 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [JetExponent.lean](../../../../../../src/New/UpperBound/Divisibility/JetExponent.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–41 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `lowColumns`, `lowBoxes`, `divisibilityBound`, `longRow`](02-lowColumns-and-3-more.md) | definitions | 44–71 | — | — | ⬜ | *not described yet* |
| 3 | [`partnerTerm`](03-partnerTerm.md) | def | 74–84 | — | — | ⬜ | *not described yet* |
| 4 | [`summable_partnerTerm`](04-summable_partnerTerm.md) | lemma | 87–104 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `heightOneColumns_eraseHeightOne`, `lowColumnCount_eraseHeightOne`, `lowBoxCount_eraseHeightOne`, `le_loss`, `placeOfInt_mul_mem_aPlaces_iff`, `IsCollision.ne_and_odd_and_dvd`](05-heightOneColumns_eraseHeightOne-and-5-more.md) | theorems | 107–151 | — | — | ⬜ | *not described yet* |
| 6 | [`collisionSum_le`](06-collisionSum_le.md) | lemma | 154–178 | — | — | ⬜ | *not described yet* |
| 7 | [`mul_collisionSum_le_loss`](07-mul_collisionSum_le_loss.md) | lemma | 181–202 | — | — | ⬜ | *not described yet* |
| 8 | [`k_mem_range_n_succ`](08-k_mem_range_n_succ.md) | lemma | 205–206 | — | — | ⬜ | *not described yet* |
| 9 | [`mul_weight_le_lowBoxes`](09-mul_weight_le_lowBoxes.md) | lemma | 209–223 | — | — | ⬜ | *not described yet* |
| 10 | [`lowColumns_le`](10-lowColumns_le.md) | lemma | 226–241 | — | — | ⬜ | *not described yet* |
| 11 | [`lowBoxes_le`](11-lowBoxes_le.md) | lemma | 244–257 | — | — | ⬜ | *not described yet* |
| 12 | [`lowColumns_lowBoxes_bounds`](12-lowColumns_lowBoxes_bounds.md) | lemma | 260–267 | — | — | ⬜ | *not described yet* |
| 13 | [`boxes_eq_aPlaces_add_low`](13-boxes_eq_aPlaces_add_low.md) | lemma | 270–283 | — | — | ⬜ | *not described yet* |
| 14 | [`boxes_sub_boxes_eraseHeightOne`](14-boxes_sub_boxes_eraseHeightOne.md) | lemma | 286–295 | — | — | ⬜ | *not described yet* |
| 15 | [`one_add_logb_boxes_le`](15-one_add_logb_boxes_le.md) | lemma | 298–319 | — | — | ⬜ | *not described yet* |
| 16 | [`posPart_sub_weight_le_posPart_longRow`](16-posPart_sub_weight_le_posPart_longRow.md) | lemma | 322–358 | — | — | ⬜ | *not described yet* |
| 17 | [`mul_posPart_weight_le`](17-mul_posPart_weight_le.md) | lemma | 361–369 | — | — | ⬜ | *not described yet* |
| 18 | [`min_longRow_add_lowColumns_add_min_lowBoxes_le`](18-min_longRow_add_lowColumns_add_min_lowBoxes_le.md) | lemma | 372–401 | — | — | ⬜ | *not described yet* |
| 19 | [`sub_le_predictedDivisibility`](19-sub_le_predictedDivisibility.md) | lemma | 404–427 | — | — | ⬜ | *not described yet* |
| 20 | [`gammaPrime_mul_lowColumns_le`](20-gammaPrime_mul_lowColumns_le.md) | lemma | 430–442 | — | — | ⬜ | *not described yet* |
| 21 | [`localPrimeSum_add_le_mul_tsum_partnerTerm_add`](21-localPrimeSum_add_le_mul_tsum_partnerTerm_add.md) | lemma | 445–534 | — | — | ⬜ | *not described yet* |
| 22 | [`le_divisibilityBound`](22-le_divisibilityBound.md) | lemma | 537–605 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Derivatives/Divisibility/Count.lean`](../../../Derivatives/Divisibility/Count.lean/README.md) · [`src/New/Derivatives/Sharpness/NearPairs.lean`](../../../Derivatives/Sharpness/NearPairs.lean/README.md)

**Used by files:** [`src/New/UpperBound/Divisibility/MarkedPrimes.lean`](../MarkedPrimes.lean/README.md)
<!-- /frag:index -->
