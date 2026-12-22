<!-- frag:readme file src/Lib/General/NumberTheory/ImaginaryQuadraticField.lean -->
# `src/Lib/General/NumberTheory/ImaginaryQuadraticField.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 654 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [ImaginaryQuadraticField.lean](../../../../../../src/Lib/General/NumberTheory/ImaginaryQuadraticField.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance (d : Nat.Primes) : Fact d.val.Prime`, `chiK`](02-instance-d-Nat.Primes-Fact-d.val.Prime-and-1-more.md) | definitions | 51–62 | — | — | ⬜ | *not described yet* |
| 3 | [`chiK_eq_legendreSym`](03-chiK_eq_legendreSym.md) | lemma | 65–65 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `quadTwist`, `entireL`, `chowlaSelbergConst`](04-quadTwist-and-2-more.md) | definitions | 68–84 | — | — | ⬜ | *not described yet* |
| 5 | [`totient_mul_totient_le_finrank`](05-totient_mul_totient_le_finrank.md) | lemma | 87–94 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `PrimeSevenModEight`, `QuadField`, `sqrtNegD`](06-PrimeSevenModEight-and-2-more.md) | definitions | 97–115 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `sqrtNegD_sq`, `isIntegral_I_mul_sqrt`](07-sqrtNegD_sq-and-1-more.md) | theorems | 118–125 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `instance : NumberField (QuadField d)`, `instance [PrimeSevenModEight d] : Fact (d % 4 = 3)`, `instance : NeZero d`](08-instance-NumberField-QuadField-d-and-2-more.md) | definitions | 128–137 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `minpoly_I_mul_sqrt`, `finrank_eq_two`](09-minpoly_I_mul_sqrt-and-1-more.md) | theorems | 140–152 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `instance : IsTotallyComplex (QuadField d)`, `instance : Unique (InfinitePlace (QuadField d))`, `embOfSqrt`](10-instance-IsTotallyComplex-QuadField-d-and-2-more.md) | definitions | 155–173 | — | — | ⬜ | *not described yet* |
| 11 | [`embOfPrimitiveRoot`](11-embOfPrimitiveRoot.md) | def | 176–190 | — | — | ⬜ | *not described yet* |
| 12 | [`four_dvd_d_add_one`](12-four_dvd_d_add_one.md) | lemma | 193–195 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `instance : IsQuadraticExtension ℚ (QuadField d)`, `instance : IsCMField (QuadField d)`](13-instance-IsQuadraticExtension-Q-QuadField-d-and-1-more.md) | definitions | 198–201 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `coe_star_eq_conj`, `star_sqrtNegD`, `abs_norm_eq_norm_sq`](14-coe_star_eq_conj-and-2-more.md) | theorems | 204–219 | — | — | ⬜ | *not described yet* |
| 15 | [`absNorm_span_eq_mul_star`](15-absNorm_span_eq_mul_star.md) | lemma | 222–233 | — | — | ⬜ | *not described yet* |
| 16 | [`betaK`](16-betaK.md) | def | 236–245 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `coe_betaK`, `star_betaK`, `betaK_mul_one_sub`](17-coe_betaK-and-2-more.md) | theorems | 248–263 | — | — | ⬜ | *not described yet* |
| 18 | [`sqrtNegDInt`](18-sqrtNegDInt.md) | abbrev | 266–268 | — | — | ⬜ | *not described yet* |
| 19 | [`sqrtNegDInt_sq`](19-sqrtNegDInt_sq.md) | lemma | 271–272 | — | — | ⬜ | *not described yet* |
| 20 | [`different_eq_span_and_adjoin_betaK`](20-different_eq_span_and_adjoin_betaK.md) | lemma | 275–306 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `exists_natCast_mem`, `charP_quotient`, `natCast_mem_iff_dvd`, `q_eq_pow_inertiaDeg`](21-exists_natCast_mem-and-3-more.md) | theorems | 309–351 | — | — | ⬜ | *not described yet* |
| 22 | [`inertiaDeg_dvd_iff_forall_pow_eq`](22-inertiaDeg_dvd_iff_forall_pow_eq.md) | lemma | 354–371 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_q_eq_pow`](23-exists_q_eq_pow.md) | lemma | 374–383 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_asIdeal_iff_of_span_eq`](24-mem_asIdeal_iff_of_span_eq.md) | lemma | 386–390 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_asIdeal_iff_of_span_eq_mul`](25-mem_asIdeal_iff_of_span_eq_mul.md) | lemma | 393–401 | — | — | ⬜ | *not described yet* |
| 26 | [`map_sqrtNegDInt_sq`](26-map_sqrtNegDInt_sq.md) | lemma | 404–413 | — | — | ⬜ | *not described yet* |
| 27 | [`chiK_two`](27-chiK_two.md) | lemma | 416–423 | — | — | ⬜ | *not described yet* |
| 28 | [`chiK_eq_pow_of_sq_eq_neg`](28-chiK_eq_pow_of_sq_eq_neg.md) | lemma | 426–442 | — | — | ⬜ | *not described yet* |
| 29 | [`eq_map_betaK_pow_iff`](29-eq_map_betaK_pow_iff.md) | lemma | 445–472 | — | — | ⬜ | *not described yet* |
| 30 | [`primeNorm`](30-primeNorm.md) | abbrev | 475–481 | — | — | ⬜ | *not described yet* |
| 31 | [`chiK_cases`](31-chiK_cases.md) | lemma | 484–490 | — | — | ⬜ | *not described yet* |
| 32 | [`two_pow_dvd_or_of_pow_eq_one`](32-two_pow_dvd_or_of_pow_eq_one.md) | lemma | 493–520 | — | — | ⬜ | *not described yet* |
| 33 | [`two_pow_le_of_pow_eq_one`](33-two_pow_le_of_pow_eq_one.md) | lemma | 523–544 | — | — | ⬜ | *not described yet* |
| 34 | [`q_eq_iff_chiK_ne_neg_one`](34-q_eq_iff_chiK_ne_neg_one.md) | lemma | 547–607 | — | — | ⬜ | *not described yet* |
| 35 | [`span_eq_or_exists_span_eq_mul`](35-span_eq_or_exists_span_eq_mul.md) | lemma | 610–632 | — | — | ⬜ | *not described yet* |
| 36 | [`prime_inert_or_eq_mul`](36-prime_inert_or_eq_mul.md) | lemma | 635–654 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/NumberTheory/EmbeddingsAndDifferent.lean`](../EmbeddingsAndDifferent.lean/README.md)

**Used by files:** [`src/Lib/Analytic/EntireLFunction.lean`](../../../Analytic/EntireLFunction.lean/README.md) · [`src/Lib/CM/Sigma/Basic.lean`](../../../CM/Sigma/Basic.lean/README.md) · [`src/Lib/Shimura/HeckeTower/HeckeData.lean`](../../../Shimura/HeckeTower/HeckeData.lean/README.md) · [`src/New/Reduction/Data/FieldsAndPlaces.lean`](../../../../New/Reduction/Data/FieldsAndPlaces.lean/README.md)
<!-- /frag:index -->
