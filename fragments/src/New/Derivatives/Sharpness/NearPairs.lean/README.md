<!-- frag:readme file src/New/Derivatives/Sharpness/NearPairs.lean -->
# `src/New/Derivatives/Sharpness/NearPairs.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 527 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [NearPairs.lean](../../../../../../src/New/Derivatives/Sharpness/NearPairs.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–53 | — | — | ⬜ | *not described yet* |
| 2 | [`ne_d_of_placeClass_eq`](02-ne_d_of_placeClass_eq.md) | lemma | 56–76 | — | — | ⬜ | *not described yet* |
| 3 | [`summable_posPart_sub_weight`](03-summable_posPart_sub_weight.md) | lemma | 79–93 | — | — | ⬜ | *not described yet* |
| 4 | [`notMem_bPlaces_of_two_partners`](04-notMem_bPlaces_of_two_partners.md) | lemma | 96–115 | — | — | ⬜ | *not described yet* |
| 5 | [`IsNearPair`](05-IsNearPair.md) | structure | 118–130 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IsNearPair.ne_d`, `IsNearPair.inert_and_odd`, `IsNearPair.inert`, `IsNearPair.odd`, `IsNearPair.pos`, `IsNearPair.partner_eq`, `IsNearPair.pow_mul_mem`](06-IsNearPair.ne_d-and-6-more.md) | theorems | 134–170 | — | — | ⬜ | *not described yet* |
| 7 | [`IsNearPair.exponent_unique`](07-IsNearPair.exponent_unique.md) | lemma | 173–183 | — | — | ⬜ | *not described yet* |
| 8 | [`IsNearPair.eq_and_eq_of_partner_eq`](08-IsNearPair.eq_and_eq_of_partner_eq.md) | lemma | 186–204 | — | — | ⬜ | *not described yet* |
| 9 | [`IsNearPair.end_ne_start`](09-IsNearPair.end_ne_start.md) | lemma | 207–221 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `padicValNat_mono_of_dvd`, `padicValNat_factorial_eq_div_add`, `div_sub_one_le_padicValNat_factorial`](10-padicValNat_mono_of_dvd-and-2-more.md) | theorems | 224–246 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `lossFactorCount`, `lossProduct`](11-lossFactorCount-and-1-more.md) | definitions | 249–261 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `lossProduct_ne_zero`, `padicValNat_factorial_lossFactorCount_le`, `padicValNat_factorial_le_add_lossProduct`, `x_pow_le_lossFactorCount`](12-lossProduct_ne_zero-and-3-more.md) | theorems | 264–288 | — | — | ⬜ | *not described yet* |
| 13 | [`padicValNat_factorial_mem_Icc_of_le`](13-padicValNat_factorial_mem_Icc_of_le.md) | lemma | 291–308 | — | — | ⬜ | *not described yet* |
| 14 | [`padicValNat_factorial_add_add_le`](14-padicValNat_factorial_add_add_le.md) | lemma | 311–328 | — | — | ⬜ | *not described yet* |
| 15 | [`lossFactorCount_div_sub_one_le`](15-lossFactorCount_div_sub_one_le.md) | lemma | 331–335 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `partnerMinTerm`, `partnerMinSum`](16-partnerMinTerm-and-1-more.md) | definitions | 338–348 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `partnerMinTerm_nonneg`, `partnerMinTerm_le_div`, `partnerMinSum_nonneg`](17-partnerMinTerm_nonneg-and-2-more.md) | theorems | 351–368 | — | — | ⬜ | *not described yet* |
| 18 | [`mul_sum_weight_sub_localPrimeSumTotal`](18-mul_sum_weight_sub_localPrimeSumTotal.md) | lemma | 371–391 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `weight_of_notMem`, `weight_of_mem`, `b_le_weight`](19-weight_of_notMem-and-2-more.md) | theorems | 394–406 | — | — | ⬜ | *not described yet* |
| 20 | [`partnerMinTerm_add_le`](20-partnerMinTerm_add_le.md) | lemma | 409–418 | — | — | ⬜ | *not described yet* |
| 21 | [`summable_partnerMinTerm`](21-summable_partnerMinTerm.md) | lemma | 421–426 | — | — | ⬜ | *not described yet* |
| 22 | [`tsum_partnerMinTerm_add_le`](22-tsum_partnerMinTerm_add_le.md) | lemma | 429–447 | — | — | ⬜ | *not described yet* |
| 23 | [`partnerMinTerm_le_of_not_isNearPair`](23-partnerMinTerm_le_of_not_isNearPair.md) | lemma | 450–466 | — | — | ⬜ | *not described yet* |
| 24 | [`partnerMinSum_le`](24-partnerMinSum_le.md) | lemma | 469–497 | — | — | ⬜ | *not described yet* |
| 25 | [`error_le_padicValNat_lossProduct`](25-error_le_padicValNat_lossProduct.md) | lemma | 500–527 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Derivatives/FormalGroup/ThetaProducts.lean`](../../FormalGroup/ThetaProducts.lean/README.md) · [`src/New/UpperBound/Size/ShortColumns.lean`](../../../UpperBound/Size/ShortColumns.lean/README.md)

**Used by files:** [`src/New/Derivatives/Sharpness/Cases.lean`](../Cases.lean/README.md) · [`src/New/UpperBound/Divisibility/JetExponent.lean`](../../../UpperBound/Divisibility/JetExponent.lean/README.md)
<!-- /frag:index -->
