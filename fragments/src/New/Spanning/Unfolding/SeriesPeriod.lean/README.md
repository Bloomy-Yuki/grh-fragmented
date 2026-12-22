<!-- frag:readme file src/New/Spanning/Unfolding/SeriesPeriod.lean -->
# `src/New/Spanning/Unfolding/SeriesPeriod.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 808 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [SeriesPeriod.lean](../../../../../../src/New/Spanning/Unfolding/SeriesPeriod.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [`ratEquiv_mem_unipotent`](02-ratEquiv_mem_unipotent.md) | lemma | 63–70 | — | — | ⬜ | *not described yet* |
| 3 | [`mem_besselS_of_ratEquiv_mem_besselGroup`](03-mem_besselS_of_ratEquiv_mem_besselGroup.md) | lemma | 73–83 | — | — | ⬜ | *not described yet* |
| 4 | [`besselChar_mul`](04-besselChar_mul.md) | lemma | 86–92 | — | — | ⬜ | *not described yet* |
| 5 | [`adelicEquiv_inclX`](05-adelicEquiv_inclX.md) | lemma | 95–110 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `besselChar_inclX`, `besselChar_mul_inv_inclX`](06-besselChar_inclX-and-1-more.md) | theorems | 113–126 | — | — | ⬜ | *not described yet* |
| 7 | [`shift_eq_smul_besselCharMatrix`](07-shift_eq_smul_besselCharMatrix.md) | lemma | 129–146 | — | — | ⬜ | *not described yet* |
| 8 | [`besselChar_eq_unipotentChar`](08-besselChar_eq_unipotentChar.md) | lemma | 149–176 | — | — | ⬜ | *not described yet* |
| 9 | [`sourceFn_eq_besselChar_mul`](09-sourceFn_eq_besselChar_mul.md) | lemma | 179–189 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `classPoint_eq_inclXFin`, `classPoint_mem_besselFin`, `inv_classPoint_mul_mem_iff`, `ratEquiv_classUnipotent_mem_besselGroup`](10-classPoint_eq_inclXFin-and-3-more.md) | theorems | 192–224 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `classSection`, `classUnipotentToReal`](11-classSection-and-1-more.md) | definitions | 227–238 | — | — | ⬜ | *not described yet* |
| 12 | [`tsum_classCutoff_realHomeomorph`](12-tsum_classCutoff_realHomeomorph.md) | lemma | 241–251 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_ratEquiv_mul_classPoint`](13-exists_ratEquiv_mul_classPoint.md) | lemma | 254–269 | — | — | ⬜ | *not described yet* |
| 14 | [`sourceFn_classSection`](14-sourceFn_classSection.md) | lemma | 272–295 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_dotProduct_besselFn_eq_integral`](15-exists_dotProduct_besselFn_eq_integral.md) | theorem | 298–328 | — | — | ⬜ | *not described yet* |
| 16 | [`integral_classCutoff_integral_mul`](16-integral_classCutoff_integral_mul.md) | lemma | 331–380 | — | — | ⬜ | *not described yet* |
| 17 | [`adelicToFin_adelicEquiv_mem_besselU`](17-adelicToFin_adelicEquiv_mem_besselU.md) | lemma | 383–389 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_eq_unipotent_mul_inclX`](18-exists_eq_unipotent_mul_inclX.md) | lemma | 392–430 | — | — | ⬜ | *not described yet* |
| 19 | [`sourceFn_mul_of_mem_stdPrincipalLevel`](19-sourceFn_mul_of_mem_stdPrincipalLevel.md) | lemma | 433–457 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_ratBessel_mul_mem_coset`](20-exists_ratBessel_mul_mem_coset.md) | lemma | 460–492 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_and_exists_classUnipotent_of_mem_coset`](21-eq_and_exists_classUnipotent_of_mem_coset.md) | lemma | 495–514 | — | — | ⬜ | *not described yet* |
| 22 | [`classWeight`](22-classWeight.md) | def | 517–526 | — | — | ⬜ | *not described yet* |
| 23 | [`measurable_classWeight`](23-measurable_classWeight.md) | lemma | 529–534 | — | — | ⬜ | *not described yet* |
| 24 | [`isCutoff_sum_classWeight`](24-isCutoff_sum_classWeight.md) | lemma | 537–579 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_integral_besselMeasure_eq_sum`](25-exists_integral_besselMeasure_eq_sum.md) | theorem | 582–642 | — | — | ⬜ | *not described yet* |
| 26 | [`sourceFormCoords_apply`](26-sourceFormCoords_apply.md) | lemma | 645–654 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_integral_poincareSeries_eq_period`](27-exists_integral_poincareSeries_eq_period.md) | theorem | 657–727 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_poincareAt_eq_poincareMap_comp`](28-exists_poincareAt_eq_poincareMap_comp.md) | theorem | 730–777 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `besselPoint`, `besselForm`, `poincare`](29-besselPoint-and-2-more.md) | definitions | 780–796 | — | — | ⬜ | *not described yet* |
| 30 | [`poincare_eq_poincareMap_comp`](30-poincare_eq_poincareMap_comp.md) | theorem | 799–808 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/QuotientMeasure/MovingTheQuotient.lean`](../../../../Lib/Adelic/QuotientMeasure/MovingTheQuotient.lean/README.md) · [`src/Lib/Weil/Periods/RealAndFinitePoints.lean`](../../../../Lib/Weil/Periods/RealAndFinitePoints.lean/README.md) · [`src/New/Spanning/Unfolding/BesselFormula.lean`](../BesselFormula.lean/README.md) · [`src/New/Spanning/Unfolding/FillingAdmissible.lean`](../FillingAdmissible.lean/README.md) · [`src/New/UpperBound/Objects/PoincareMap.lean`](../../../UpperBound/Objects/PoincareMap.lean/README.md)

**Used by files:** [`src/New/Spanning/SecondMoment/SpanningTheorem.lean`](../../SecondMoment/SpanningTheorem.lean/README.md)
<!-- /frag:index -->
