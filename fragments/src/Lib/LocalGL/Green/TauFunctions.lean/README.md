<!-- frag:readme file src/Lib/LocalGL/Green/TauFunctions.lean -->
# `src/Lib/LocalGL/Green/TauFunctions.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 864 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [TauFunctions.lean](../../../../../../src/Lib/LocalGL/Green/TauFunctions.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `monicsOfDegree`, `faithfulChar`, `IsFaithfulMulChar`, `thetaExponent`](02-monicsOfDegree-and-3-more.md) | definitions | 71–104 | — | — | ⬜ | *not described yet* |
| 3 | [`apply_eq_exp_pow_thetaExponent`](03-apply_eq_exp_pow_thetaExponent.md) | theorem | 107–118 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `thetaChar`, `chosenRoot`](04-thetaChar-and-1-more.md) | definitions | 121–127 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `aeval_chosenRoot`, `chosenRoot_X_sub_C`](05-aeval_chosenRoot-and-1-more.md) | theorems | 130–140 | — | — | ⬜ | *not described yet* |
| 6 | [`greenTau`](06-greenTau.md) | def | 143–148 | — | — | ⬜ | *not described yet* |
| 7 | [`labelChar`](07-labelChar.md) | def | 151–162 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `IsLabel`, `detChar`, `hyperplaneSum`](08-IsLabel-and-2-more.md) | definitions | 165–180 | — | — | ⬜ | *not described yet* |
| 9 | [`labelIdem`](09-labelIdem.md) | def | 183–197 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_thetaChar_eq_pow`](10-exists_thetaChar_eq_pow.md) | lemma | 200–222 | — | — | ⬜ | *not described yet* |
| 11 | [`thetaChar_apply_pow`](11-thetaChar_apply_pow.md) | lemma | 225–245 | — | — | ⬜ | *not described yet* |
| 12 | [`thetaChar_mul`](12-thetaChar_mul.md) | lemma | 248–258 | — | — | ⬜ | *not described yet* |
| 13 | [`thetaChar_eq_apply_norm_pow`](13-thetaChar_eq_apply_norm_pow.md) | lemma | 261–279 | — | — | ⬜ | *not described yet* |
| 14 | [`eq_one_of_thetaChar_algebraMap_eq_one`](14-eq_one_of_thetaChar_algebraMap_eq_one.md) | lemma | 282–310 | — | — | ⬜ | *not described yet* |
| 15 | [`charName`](15-charName.md) | def | 313–336 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `charName_symm_apply`, `thetaChar_charName`, `charName_pow_eq_one`, `labelChar_eq_greenTau`](16-charName_symm_apply-and-3-more.md) | theorems | 339–386 | — | — | ⬜ | *not described yet* |
| 17 | [`isCuspidal_greenTau`](17-isCuspidal_greenTau.md) | lemma | 389–404 | — | — | ⬜ | *not described yet* |
| 18 | [`greenTau_eq_zero_of_dim_ne`](18-greenTau_eq_zero_of_dim_ne.md) | lemma | 407–409 | — | — | ⬜ | *not described yet* |
| 19 | [`aroots_map_frobenius_pow`](19-aroots_map_frobenius_pow.md) | lemma | 412–424 | — | — | ⬜ | *not described yet* |
| 20 | [`root_pow_card_pow_pred_eq_one`](20-root_pow_card_pow_pred_eq_one.md) | lemma | 427–436 | — | — | ⬜ | *not described yet* |
| 21 | [`rankPart_greenCuspidal_pow`](21-rankPart_greenCuspidal_pow.md) | lemma | 439–465 | — | — | ⬜ | *not described yet* |
| 22 | [`greenTau_eq`](22-greenTau_eq.md) | lemma | 468–491 | — | — | ⬜ | *not described yet* |
| 23 | [`finMean_conj_mul_eq_ite`](23-finMean_conj_mul_eq_ite.md) | lemma | 494–506 | — | — | ⬜ | *not described yet* |
| 24 | [`aroots_charpoly_mulLeft`](24-aroots_charpoly_mulLeft.md) | lemma | 509–523 | — | — | ⬜ | *not described yet* |
| 25 | [`count_aroots_eq_ite`](25-count_aroots_eq_ite.md) | lemma | 526–538 | — | — | ⬜ | *not described yet* |
| 26 | [`rankInner_greenTau`](26-rankInner_greenTau.md) | lemma | 541–652 | — | — | ⬜ | *not described yet* |
| 27 | [`IsLabel.induction_irreducible_mul`](27-IsLabel.induction_irreducible_mul.md) | lemma | 655–695 | — | — | ⬜ | *not described yet* |
| 28 | [`IsLabel.map`](28-IsLabel.map.md) | lemma | 698–702 | — | — | ⬜ | *not described yet* |
| 29 | [`_root_.sub_mul_pow_mul_prod_le_mul_prod`](29-_root_.sub_mul_pow_mul_prod_le_mul_prod.md) | lemma | 705–723 | — | — | ⬜ | *not described yet* |
| 30 | [Short definitions: `powerBasisOne`, `identityIndicator`](30-powerBasisOne-and-1-more.md) | definitions | 726–735 | — | — | ⬜ | *not described yet* |
| 31 | [`mulMoebius_greenCuspidal_one_mul`](31-mulMoebius_greenCuspidal_one_mul.md) | lemma | 738–746 | — | — | ⬜ | *not described yet* |
| 32 | [`rankInner_greenTau_mul_mulMoebius`](32-rankInner_greenTau_mul_mulMoebius.md) | lemma | 749–782 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_le_rankInner_labelChar_mul_eq`](33-exists_le_rankInner_labelChar_mul_eq.md) | lemma | 785–801 | — | — | ⬜ | *not described yet* |
| 34 | [`labelChar_degree_bounds`](34-labelChar_degree_bounds.md) | lemma | 804–864 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/LocalGL/Green/CuspidalFunctions.lean`](../CuspidalFunctions.lean/README.md)

**Used by files:** [`src/Lib/General/Geometry/GaloisCovers.lean`](../../../General/Geometry/GaloisCovers.lean/README.md)
<!-- /frag:index -->
