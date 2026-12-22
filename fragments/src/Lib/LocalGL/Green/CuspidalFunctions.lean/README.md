<!-- frag:readme file src/Lib/LocalGL/Green/CuspidalFunctions.lean -->
# `src/Lib/LocalGL/Green/CuspidalFunctions.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 782 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [CuspidalFunctions.lean](../../../../../../src/Lib/LocalGL/Green/CuspidalFunctions.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`crapo_complementation`](02-crapo_complementation.md) | lemma | 61–92 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `moebius_mul_constOne`, `sum_moebius_simClassOf_endOnSub`](03-moebius_mul_constOne-and-1-more.md) | theorems | 95–110 | — | — | ⬜ | *not described yet* |
| 4 | [`isSemisimple_of_moebius_ne_zero`](04-isSemisimple_of_moebius_ne_zero.md) | lemma | 113–140 | — | — | ⬜ | *not described yet* |
| 5 | [`moebius_eq_one_of_dim_eq_zero`](05-moebius_eq_one_of_dim_eq_zero.md) | lemma | 143–145 | — | — | ⬜ | *not described yet* |
| 6 | [`blockAverage_mulMoebius`](06-blockAverage_mulMoebius.md) | lemma | 148–205 | — | — | ⬜ | *not described yet* |
| 7 | [`conj_moebius`](07-conj_moebius.md) | lemma | 208–216 | — | — | ⬜ | *not described yet* |
| 8 | [`greenCuspidal_mul_constOne`](08-greenCuspidal_mul_constOne.md) | lemma | 219–245 | — | — | ⬜ | *not described yet* |
| 9 | [`greenCuspidal_eq_zero_of_dim_lt_one`](09-greenCuspidal_eq_zero_of_dim_lt_one.md) | lemma | 248–251 | — | — | ⬜ | *not described yet* |
| 10 | [`isCuspidal_greenCuspidal`](10-isCuspidal_greenCuspidal.md) | lemma | 254–270 | — | — | ⬜ | *not described yet* |
| 11 | [`charpoly_eq_pow_of_isNilpotent`](11-charpoly_eq_pow_of_isNilpotent.md) | lemma | 273–309 | — | — | ⬜ | *not described yet* |
| 12 | [`Hall.IsCuspidal.exists_charpoly_eq_pow`](12-Hall.IsCuspidal.exists_charpoly_eq_pow.md) | lemma | 312–383 | — | — | ⬜ | *not described yet* |
| 13 | [`greenCuspidal_simClassOf_eq_mul`](13-greenCuspidal_simClassOf_eq_mul.md) | lemma | 386–429 | — | — | ⬜ | *not described yet* |
| 14 | [`card_GL_eq_prod`](14-card_GL_eq_prod.md) | lemma | 432–472 | — | — | ⬜ | *not described yet* |
| 15 | [`sum_moebius_endOnQuot_eq_zero_of_ne_top`](15-sum_moebius_endOnQuot_eq_zero_of_ne_top.md) | lemma | 475–493 | — | — | ⬜ | *not described yet* |
| 16 | [`moebius_and_greenCuspidal_lsmul`](16-moebius_and_greenCuspidal_lsmul.md) | lemma | 496–580 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `moebius_simClassOf_lsmul`, `greenCuspidal_simClassOf_lsmul`](17-moebius_simClassOf_lsmul-and-1-more.md) | theorems | 583–598 | — | — | ⬜ | *not described yet* |
| 18 | [`mulMoebius_greenCuspidal_lsmul`](18-mulMoebius_greenCuspidal_lsmul.md) | lemma | 601–644 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_conj_mulLeft_eq`](19-exists_conj_mulLeft_eq.md) | lemma | 647–699 | — | — | ⬜ | *not described yet* |
| 20 | [`rankInner_greenCuspidal_mulMoebius`](20-rankInner_greenCuspidal_mulMoebius.md) | lemma | 702–774 | — | — | ⬜ | *not described yet* |
| 21 | [`instance : Fact (ringChar k).Prime`](21-instance-Fact-ringChar-k-.Prime.md) | instance | 777–782 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/MatrixPolynomials.lean`](../../../General/LinearAlgebra/MatrixPolynomials.lean/README.md) · [`src/Lib/General/NumberTheory/FrobeniusOrbits.lean`](../../../General/NumberTheory/FrobeniusOrbits.lean/README.md) · [`src/Lib/LocalGL/Green/HallAlgebra.lean`](../HallAlgebra.lean/README.md)

**Used by files:** [`src/Lib/LocalGL/Green/TauFunctions.lean`](../TauFunctions.lean/README.md) · [`src/Lib/LocalGL/Shintani/CosetDescent.lean`](../../Shintani/CosetDescent.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/DefectCount.lean`](../../../../New/UpperBound/ElementaryDivisors/DefectCount.lean/README.md)
<!-- /frag:index -->
