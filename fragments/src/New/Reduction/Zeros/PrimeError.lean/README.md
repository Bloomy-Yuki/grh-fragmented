<!-- frag:readme file src/New/Reduction/Zeros/PrimeError.lean -->
# `src/New/Reduction/Zeros/PrimeError.lean`

<!-- frag:description -->
Defines the remainder of the weighted prime sum and connects it with zeros. With $\lambda(n)=\Lambda(n)\bigl(1-\bigl(\tfrac{n}{d}\bigr)\bigr)$ for $n\equiv 1$ mod $q$ and $\lambda(n)=0$ otherwise,

$$R_q(x)=\sum_{n\leq x}\lambda(n)\Bigl(\frac1n-\frac1x\Bigr)-\frac{\log x}{\varphi(q)}-c_q$$

with an explicit constant $c_q$. The main result, `New.isPolar_primeRemainder`, says that the Laplace transform of $v\mapsto R_q(e^v)$ continues meromorphically, with at most simple poles in $\operatorname{Re}s\gt0$, and that its residues count zeros of the $L$-functions mod $q$ minus zeros of their twists by $(\cdot/d)$. Zeros of the two kinds at the same point can cancel; the criterion in `Criterion.lean` avoids this by its choice of $d$.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 483 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [PrimeError.lean](../../../../../../src/New/Reduction/Zeros/PrimeError.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–41 | 9/10 | low | ⬜ | Set-up of the file on the weighted prime-counting remainder R_q and the poles of its Laplace transform. |
| 2 | [Short definitions: `lambdaKResidueClass`, `lambdaKSum`, `logDerivMean`, `primeRemainder`](02-lambdaKResidueClass-and-3-more.md) | definitions | 44–72 | 8/10 | medium | ⬜ | Defines the weight λ(n), its normalised partial sums, the function G_q and the remainder R_q(x). |
| 3 | [Short theorems: `one_sub_chiK_mem_Icc`, `lambdaKResidueClass_nonneg`](03-one_sub_chiK_mem_Icc-and-1-more.md) | theorems | 75–85 | 9/10 | low | ⬜ | 0 ≤ 1 − (n/d) ≤ 2 for the Legendre symbol, hence the weight λ(n) is nonnegative. |
| 4 | [`lambdaKResidueClass_le_two_mul_vonMangoldt`](04-lambdaKResidueClass_le_two_mul_vonMangoldt.md) | lemma | 88–96 | 10/10 | low | ⬜ | The weight satisfies λ(n) ≤ 2Λ(n), with Λ the von Mangoldt function. |
| 5 | [`lambdaKResidueClass_le_two_mul`](05-lambdaKResidueClass_le_two_mul.md) | lemma | 99–103 | 9/10 | low | ⬜ | Crude bound λ(n) ≤ 2n for the weight. |
| 6 | [`sum_vonMangoldt_div_le`](06-sum_vonMangoldt_div_le.md) | lemma | 106–127 | 9/10 | low | ⬜ | Mertens-type bound: the sum of Λ(n)/n over n ≤ N is at most 2 log N. |
| 7 | [`lambdaKResidueClass_nonneg_and_abs_le`](07-lambdaKResidueClass_nonneg_and_abs_le.md) | lemma | 130–134 | 9/10 | low | ⬜ | Both size facts in one statement: λ(n) ≥ 0 and \|λ(n)\| ≤ 2n. |
| 8 | [`abs_lambdaKSum_exp_le`](08-abs_lambdaKSum_exp_le.md) | lemma | 137–158 | 9/10 | low | ⬜ | The normalised partial sums S_r(e^v) have absolute value at most 2e^v, for every real v. |
| 9 | [`re_logDerivMean_one_eq_add_re_logDeriv`](09-re_logDerivMean_one_eq_add_re_logDeriv.md) | lemma | 161–179 | 8/10 | low | ⬜ | For q = 1: re G₁(1) = −1 − γ + re E'/E(1), where E is the L-function of the Legendre symbol mod d. |
| 10 | [Short theorems: `re_logDerivMean_one`, `analyticAt_logDerivMean_of_one_le_re`](10-re_logDerivMean_one-and-1-more.md) | theorems | 182–193 | 9/10 | low | ⬜ | re G₁(1) = −1 − (Chowla–Selberg constant of d); G_q is analytic on the half-plane re s ≥ 1. |
| 11 | [`abs_primeRemainder_exp_le`](11-abs_primeRemainder_exp_le.md) | lemma | 196–213 | 9/10 | low | ⬜ | Growth of the remainder: \|R_q(e^v)\| ≤ (\|re G_q(1)\| + 5)·e^v for v ≥ 0. |
| 12 | [`primeRemainder_eq_sum_posPart`](12-primeRemainder_eq_sum_posPart.md) | lemma | 216–233 | 9/10 | low | ⬜ | R_q(z) as a sum over n ≤ A of λ(n) times the positive part of 1/n − 1/z, for any A ≥ ⌊z⌋. |
| 13 | [`primeRemainder_eq_sum`](13-primeRemainder_eq_sum.md) | lemma | 236–247 | 9/10 | low | ⬜ | The same formula for R_q(z), scaled by A: sum of λ(n)·(A/n − A/z)⁺/A over n ≤ A, for A ≥ z. |
| 14 | [`LSeries_lambdaKResidueClass`](14-LSeries_lambdaKResidueClass.md) | lemma | 250–284 | 8/10 | low | ⬜ | For re s > 2, the Dirichlet series of λ is (s + r − 1) times a Laplace transform of its partial sums. |
| 15 | [`LSeries_lambdaKResidueClass_eq_add_logDerivMean`](15-LSeries_lambdaKResidueClass_eq_add_logDerivMean.md) | lemma | 287–317 | 9/10 | medium | ⬜ | For re s > 1, d odd and prime to q: the Dirichlet series of λ equals s/(φ(q)(s − 1)) + G_q(s). |
| 16 | [`integral_primeRemainder`](16-integral_primeRemainder.md) | lemma | 320–358 | 8/10 | medium | ⬜ | For re s > 2, the transform of R_q(e^v) equals (G_q(s)/s − re G_q(1))/(s − 1). |
| 17 | [`ofReal_re_logDerivMean_one`](17-ofReal_re_logDerivMean_one.md) | lemma | 361–386 | 9/10 | low | ⬜ | For d odd and prime to q, the number G_q(1) is real. |
| 18 | [`tendsto_sub_mul_logDerivMean`](18-tendsto_sub_mul_logDerivMean.md) | lemma | 389–415 | 9/10 | medium | ⬜ | G_q has at most a simple pole at any ρ; its residue is the mean of ord_ρ of the twisted minus untwisted L. |
| 19 | [`tendsto_logDerivMean_residue`](19-tendsto_logDerivMean_residue.md) | lemma | 418–439 | 9/10 | medium | ⬜ | Residue at ρ ≠ 0, 1 of (G_q(z)/z − κ)/(z − 1): mean of untwisted minus twisted orders over ρ(1 − ρ). |
| 20 | [`isPolar_primeRemainder`](20-isPolar_primeRemainder.md) | lemma | 442–483 | 8/10 | medium | ⬜ | The transform of R_q(e^v) is meromorphic with simple poles in re s > 0, residues given by orders of L-zeros. |

**Uses files:** [`src/Lib/Analytic/EntireLFunction.lean`](../../../../Lib/Analytic/EntireLFunction.lean/README.md)

**Used by files:** [`src/New/Reduction/Data/AdmissibleData.lean`](../../Data/AdmissibleData.lean/README.md) · [`src/New/Reduction/Zeros/Criterion.lean`](../Criterion.lean/README.md) · [`src/New/Reduction/Zeros/PrimeNumberTheorem.lean`](../PrimeNumberTheorem.lean/README.md)
<!-- /frag:index -->
