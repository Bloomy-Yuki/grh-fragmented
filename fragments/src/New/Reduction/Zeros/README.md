<!-- frag:readme dir src/New/Reduction/Zeros -->
# `src/New/Reduction/Zeros/`

<!-- frag:description -->
The analytic side: how a one-sided bound for primes excludes zeros of $L$-functions. `PrimeError` defines the remainder $R_q$ and finds the poles of its transform at zeros of $L$-functions, `PrimeNumberTheorem` shows that $R_q(y)\to0$, and `Criterion` combines the poles with Landau's lemma:

$$R_{q_0}(x)\leq x^{\beta-1}\ \text{for large}\ x\implies L(\rho,\psi)\neq0\ \text{for}\ \operatorname{Re}\rho\gt\beta,\ \rho\neq1 .$$

The left side is needed for all primes $d$ of one residue class. These files use classical analytic number theory only, no automorphic forms.
<!-- /frag:description -->

<!-- frag:index -->
| Entry | Type | Fragments | Reviewed | Avg health | Needs attention |
|---|---|---|---|---|---|
| [Criterion.lean](Criterion.lean/README.md) | file | 2 | 0/2 | 8.5/10 | 1 high risk |
| [PrimeError.lean](PrimeError.lean/README.md) | file | 20 | 0/20 | 8.8/10 |  |
| [PrimeNumberTheorem.lean](PrimeNumberTheorem.lean/README.md) | file | 13 | 0/13 | 9.2/10 |  |
<!-- /frag:index -->
