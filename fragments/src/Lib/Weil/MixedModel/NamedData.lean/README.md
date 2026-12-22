<!-- frag:readme file src/Lib/Weil/MixedModel/NamedData.lean -->
# `src/Lib/Weil/MixedModel/NamedData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 650 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [NamedData.lean](../../../../../../src/Lib/Weil/MixedModel/NamedData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `heisenbergCombination`, `schrodingerOp`](02-heisenbergCombination-and-1-more.md) | definitions | 71–82 | — | — | ⬜ | *not described yet* |
| 3 | [`commute_schrodingerOp`](03-commute_schrodingerOp.md) | lemma | 85–108 | — | — | ⬜ | *not described yet* |
| 4 | [`integrated_schrodingerOp`](04-integrated_schrodingerOp.md) | lemma | 111–119 | — | — | ⬜ | *not described yet* |
| 5 | [`commute_rho_schrodingerOp`](05-commute_rho_schrodingerOp.md) | lemma | 122–139 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `schrodingerOp_projOn`, `smul_schrodingerOp`](06-schrodingerOp_projOn-and-1-more.md) | theorems | 142–150 | — | — | ⬜ | *not described yet* |
| 7 | [`finVec_idem_smul_snd_eq_zero_of_disjoint`](07-finVec_idem_smul_snd_eq_zero_of_disjoint.md) | lemma | 153–161 | — | — | ⬜ | *not described yet* |
| 8 | [`projOn_schrodingerOp_vacElem`](08-projOn_schrodingerOp_vacElem.md) | lemma | 164–175 | — | — | ⬜ | *not described yet* |
| 9 | [`localInner_boxIndicator_mulVec`](09-localInner_boxIndicator_mulVec.md) | lemma | 178–213 | — | — | ⬜ | *not described yet* |
| 10 | [`fourier_boxIndicator`](10-fourier_boxIndicator.md) | lemma | 216–243 | — | — | ⬜ | *not described yet* |
| 11 | [`dataInner_heisenbergCombination`](11-dataInner_heisenbergCombination.md) | lemma | 246–304 | — | — | ⬜ | *not described yet* |
| 12 | [`schrodingerOp_schrodingerCombination`](12-schrodingerOp_schrodingerCombination.md) | lemma | 307–316 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `schrodingerOp_schrodingerAct_boxIndicator`, `schrodingerOp_boxIndicator`](13-schrodingerOp_schrodingerAct_boxIndicator-and-1-more.md) | theorems | 319–335 | — | — | ⬜ | *not described yet* |
| 14 | [`rho_schrodingerOp`](14-rho_schrodingerOp.md) | lemma | 337–349 | — | — | ⬜ | *not described yet* |
| 15 | [`dataInner_schrodingerOp`](15-dataInner_schrodingerOp.md) | lemma | 352–364 | — | — | ⬜ | *not described yet* |
| 16 | [`finVec_zero`](16-finVec_zero.md) | lemma | 367–392 | — | — | ⬜ | *not described yet* |
| 17 | [`CoordChange.map_schrodingerOp`](17-CoordChange.map_schrodingerOp.md) | lemma | 395–424 | — | — | ⬜ | *not described yet* |
| 18 | [`Space.boxProd_projOn`](18-Space.boxProd_projOn.md) | lemma | 427–441 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `Space.schrodingerOp_mem_finitePart_of_mem`, `Space.schrodingerOp_mem_finitePart`](19-Space.schrodingerOp_mem_finitePart_of_mem-and-1-more.md) | theorems | 444–459 | — | — | ⬜ | *not described yet* |
| 20 | [`Space.boxProd_schrodingerOp`](20-Space.boxProd_schrodingerOp.md) | lemma | 462–495 | — | — | ⬜ | *not described yet* |
| 21 | [`schrodingerOp_union`](21-schrodingerOp_union.md) | lemma | 498–550 | — | — | ⬜ | *not described yet* |
| 22 | [`map_snd_adeleMatrix`](22-map_snd_adeleMatrix.md) | lemma | 553–558 | — | — | ⬜ | *not described yet* |
| 23 | [`omega_schrodingerOp`](23-omega_schrodingerOp.md) | lemma | 561–607 | — | — | ⬜ | *not described yet* |
| 24 | [`omega_schrodingerOp_of_mem_supportedOn`](24-omega_schrodingerOp_of_mem_supportedOn.md) | lemma | 610–650 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Construction/ProductsAndTransport.lean`](../../Construction/ProductsAndTransport.lean/README.md)

**Used by files:** [`src/Lib/Weil/DualPair/Defs.lean`](../../DualPair/Defs.lean/README.md) · [`src/Lib/Weil/MixedModel/ZeroTerm.lean`](../ZeroTerm.lean/README.md)
<!-- /frag:index -->
