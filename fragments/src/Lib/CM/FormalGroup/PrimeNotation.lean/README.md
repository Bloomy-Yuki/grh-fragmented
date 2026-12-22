<!-- frag:readme file src/Lib/CM/FormalGroup/PrimeNotation.lean -->
# `src/Lib/CM/FormalGroup/PrimeNotation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 464 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [PrimeNotation.lean](../../../../../../src/Lib/CM/FormalGroup/PrimeNotation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`piPrime`](02-piPrime.md) | def | 51–52 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `exists_primeNorm_eq_pow`, `one_lt_primeNorm`, `coprime_primeNorm_sub_one`](03-exists_primeNorm_eq_pow-and-2-more.md) | theorems | 55–71 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `instance (d p : ℕ) [Fact d.Prime] [Fact p.Prime] : NeZero (…`, `piPrimeValuation`](04-instance-d-p-N-Fact-d.Prime-Fact-p.Prime-NeZero-and-1-more.md) | definitions | 74–82 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `piPrimeValuation_self`, `piPrimeValuation_of_ne`, `piPrimeValuation_pos`, `piPrimeValuation_le_one`, `half_le_piPrimeValuation`, `chiK_self`, `ne_of_chiK_ne_zero`](05-piPrimeValuation_self-and-6-more.md) | theorems | 85–110 | — | — | ⬜ | *not described yet* |
| 6 | [`varpiValuation`](06-varpiValuation.md) | def | 113–117 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `varpiValuation_of_split`, `varpiValuation_of_inert`, `varpiValuation_self`, `varpiValuation_nonneg`, `varpiValuation_le_one_div_sub_one`](07-varpiValuation_of_split-and-4-more.md) | theorems | 120–145 | — | — | ⬜ | *not described yet* |
| 8 | [`gammaPrime`](08-gammaPrime.md) | def | 148–151 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `gammaPrime_of_split`, `gammaPrime_of_inert`, `gammaPrime_self`, `gammaPrime_nonneg`, `gammaPrime_le_one_div`, `gammaPrime_le_one`](09-gammaPrime_of_split-and-5-more.md) | theorems | 154–183 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `partnerExponents`, `positivePartnerExponents`](10-partnerExponents-and-1-more.md) | definitions | 186–198 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `mem_partnerExponents`, `mem_positivePartnerExponents`](11-mem_partnerExponents-and-1-more.md) | theorems | 201–206 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `instance (d p : ℕ) [Fact d.Prime] : DecidablePred (· ∈ part…`, `instance (d p : ℕ) [Fact d.Prime] : DecidablePred (· ∈ posi…`](12-instance-d-p-N-Fact-d.Prime-DecidablePred-part-and-1-more.md) | definitions | 209–215 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `chiK_ne_one_of_mem_partnerExponents`, `one_mem_positivePartnerExponents`, `partnerExponents_of_inert`, `positivePartnerExponents_of_split`](13-chiK_ne_one_of_mem_partnerExponents-and-3-more.md) | theorems | 218–236 | — | — | ⬜ | *not described yet* |
| 14 | [`one_sub_chiK_pow_div_two`](14-one_sub_chiK_pow_div_two.md) | lemma | 239–253 | — | — | ⬜ | *not described yet* |
| 15 | [`hasSum_gammaPrime`](15-hasSum_gammaPrime.md) | lemma | 256–289 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `hasSum_div_pow_positivePartnerExponents`, `piPrime_mem_quadInt`, `piPrime_ne_zero`, `piPrime_mul_conj`](16-hasSum_div_pow_positivePartnerExponents-and-3-more.md) | theorems | 292–326 | — | — | ⬜ | *not described yet* |
| 17 | [`norm_piPrime`](17-norm_piPrime.md) | lemma | 329–343 | — | — | ⬜ | *not described yet* |
| 18 | [`norm_piPrime_lt_one`](18-norm_piPrime_lt_one.md) | lemma | 346–350 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_piPrime_eq_rpow_pow`](19-norm_piPrime_eq_rpow_pow.md) | lemma | 353–365 | — | — | ⬜ | *not described yet* |
| 20 | [`piPrimeInt`](20-piPrimeInt.md) | def | 368–371 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `coe_piPrimeInt`, `norm_piPrimeInt`](21-coe_piPrimeInt-and-1-more.md) | theorems | 374–380 | — | — | ⬜ | *not described yet* |
| 22 | [`piPrimeInt_dvd_natCast`](22-piPrimeInt_dvd_natCast.md) | lemma | 383–394 | — | — | ⬜ | *not described yet* |
| 23 | [`QuadField.star_ne_of_chiK_eq_one`](23-QuadField.star_ne_of_chiK_eq_one.md) | lemma | 397–429 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_mul_conj_eq_pow`](24-exists_mul_conj_eq_pow.md) | lemma | 432–464 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../../General/NumberTheory/PadicLimitsValuation.lean/README.md)

**Used by files:** [`src/Lib/CM/FormalGroup/InseparableDegree.lean`](../InseparableDegree.lean/README.md) · [`src/New/UpperBound/Size/ShortColumns.lean`](../../../../New/UpperBound/Size/ShortColumns.lean/README.md)
<!-- /frag:index -->
