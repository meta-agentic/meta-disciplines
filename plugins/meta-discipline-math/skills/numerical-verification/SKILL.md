---
name: numerical-verification
description: "Use whenever a number comes out of a computation — a discretised ODE or PDE solve, an iterative solver, a quadrature, a floating-point evaluation, a Monte Carlo estimate — and whenever someone says 'converged', picks a test tolerance, or reviews a simulation result. Enforces code verification by manufactured solutions with an observed order of accuracy, solution verification by Richardson extrapolation and the grid convergence index (safety factor 1.25 or 3.0), solver-tolerance sensitivity, floating-point hygiene (machine epsilon, conditioning, cancellation, compensated summation, a higher-precision reference) and honest Monte Carlo error (σ/√N, effective sample size, heavy tails, seeds). Emits a convergence table and the numerical uncertainty u_num for the result record."
---

# Numerical Verification

The discipline of knowing how much of a computed number is the computation's own error. A solver always returns digits; verification says how many of them belong to the mathematical problem and how many to the grid, the stopping rule, the arithmetic and the sample size. It answers "are the equations solved right?", which is mathematics, and it comes before the physics pack's `simulation-credibility` asks "are they the right equations?".

Its product is one term, $u_{num}$, entered in the result record of [measurement-uncertainty](../measurement-uncertainty/SKILL.md). The scheme and its stability belong to [differential-equations](../differential-equations/SKILL.md), the conditioning of linear systems to [linear-algebra](../linear-algebra/SKILL.md), truncation orders to [calculus-and-analysis](../calculus-and-analysis/SKILL.md), and the conditions of the limit theorems to [probability-and-statistics](../probability-and-statistics/SKILL.md).

## Method

1. **Split the numerical error by source.** $\delta_{num}=\delta_{disc}+\delta_{iter}+\delta_{round}+\delta_{samp}$: discretisation (truncation), incomplete iteration, round-off, statistical sampling. Estimate each on its own. Drive iteration and round-off error at least two orders of magnitude below the discretisation error before any grid study, or the observed order measures the stopping rule instead of the scheme.
2. **Code verification: the method of manufactured solutions.** Choose a smooth analytic $u_m$ that exercises every term of the operator $\mathcal L$ (no symmetry, no vanishing derivative), derive the source $s=\mathcal L(u_m)$ with `config.cas`, solve $\mathcal L(u)=s$ with boundary and initial data taken from $u_m$, and measure $e_h=\lVert u_h-u_m\rVert$ in the $L_2$ and $L_\infty$ norms on at least three systematically refined grids. The observed order of accuracy between spacings $h$ and $h/r$ is $$\hat p=\frac{\ln\left(e_h/e_{h/r}\right)}{\ln r},$$ and it must equal the formal order $p_f$ of the scheme as $h\to0$. A lower order is a defect (a term, a boundary closure, a limiter), never a tolerance to relax. An exact solution of a simplified case verifies only the terms that case keeps.
3. **Solution verification: Richardson extrapolation and the grid convergence index.** On the real problem there is no exact solution, so the error is estimated from three grids, fine to coarse $h_1<h_2<h_3$, with refinement ratio $r=h_2/h_1=h_3/h_2$ (at least 1.3) and results $\phi_1,\phi_2,\phi_3$. With $\varepsilon_{21}=\phi_2-\phi_1$ and $\varepsilon_{32}=\phi_3-\phi_2$: $$\hat p=\frac{\ln\left(\varepsilon_{32}/\varepsilon_{21}\right)}{\ln r},\qquad \phi_{ext}=\phi_1+\frac{\phi_1-\phi_2}{r^{\hat p}-1},\qquad \mathrm{GCI}_{21}=F_s\,\frac{\lvert\phi_1-\phi_2\rvert}{r^{\hat p}-1}.$$ The ratio $R=\varepsilon_{21}/\varepsilon_{32}$ classifies the convergence: $0<R<1$ monotone, $-1<R<0$ oscillatory, $\lvert R\rvert\ge1$ divergent, and only the first supports the formulas (unequal ratios need the iterative form of $\hat p$). Use $F_s=1.25$ with three or more grids and $\hat p$ in agreement with $p_f$; use $F_s=3.0$ with two grids, where $p_f$ replaces $\hat p$. An observed order above the formal one is not credited: cap $\hat p$ at $p_f$. The GCI is an expanded uncertainty at about 95 % on the fine-grid value; $u_{disc}=\mathrm{GCI}/k$, with $k=2$ if the error is taken as Gaussian about $\phi_1$ and $k=1.15$ for the shifted, one-sided error distribution discussed in ASME V&V 20, which gives the larger $u_{disc}$. State which.
4. **Iteration and solver tolerances.** A residual is not an error. For $A x=b$ with computed $\hat x$ and $r=b-A\hat x$, $$\frac{\lVert x-\hat x\rVert}{\lVert x\rVert}\le\kappa(A)\,\frac{\lVert r\rVert}{\lVert b\rVert}.$$ For an iteration contracting at rate $\rho=\lVert x_{k+1}-x_k\rVert/\lVert x_k-x_{k-1}\rVert<1$, $\lVert x^\ast-x_{k+1}\rVert\le\frac{\rho}{1-\rho}\lVert x_{k+1}-x_k\rVert$: a small step is a small error only when $\rho$ is far from 1. An adaptive integrator's `rtol`/`atol` bound the *local* error per step, not the global one: rerun with the tolerance tightened by 10 or 100 and take the change in the result as $\delta_{iter}$; a drifting invariant (energy, mass) is the independent witness.
5. **Floating point.** In IEEE 754 binary64 the machine epsilon is $\epsilon=2^{-52}\approx2.2\times10^{-16}$ and the unit round-off $\mathbf u=\epsilon/2$. The relative condition number $\kappa_f(x)=\lvert x\,f'(x)/f(x)\rvert$ bounds what any algorithm can deliver: forward error $\lesssim\kappa\times$ backward error, so a backward-stable method returns a relative error of about $\kappa\,\mathbf u$ and loses $\log_{10}\kappa$ digits. Subtracting nearly equal numbers amplifies their relative error by $(\lvert a\rvert+\lvert b\rvert)/\lvert a-b\rvert$: reformulate ($1-\cos x=2\sin^2\tfrac x2$, `expm1`, `log1p`, the stable root of a quadratic). Recursive summation of $n$ terms has the error bound $(n-1)\,\mathbf u\sum\lvert x_i\rvert$, compensated (Kahan) summation about $2\,\mathbf u\sum\lvert x_i\rvert$, pairwise $\log_2 n\,\mathbf u\sum\lvert x_i\rvert$. A finite-difference derivative has an optimal step: $h\sim\sqrt{\mathbf u}\,\lvert x\rvert$ forward, $h\sim\mathbf u^{1/3}\lvert x\rvert$ central; below it round-off grows as $\mathbf u/h$. Measure $\delta_{round}$ by recomputing at higher precision (twice the digits, or arbitrary precision through `config.cas`) and differencing: it isolates round-off, not truncation.
6. **Monte Carlo sampling error.** For $\hat\mu=\frac1N\sum_i g(x_i)$ with independent draws and finite variance, $u_{samp}=s/\sqrt N$: each further digit costs 100 times the samples. Weighted (importance) samples count as $N_{\mathrm{eff}}=(\sum_i w_i)^2/\sum_i w_i^2$; correlated chains as $N_{\mathrm{eff}}=N/\tau$ with $\tau=1+2\sum_{k\ge1}\rho_k$ the integrated autocorrelation time, or by batch means. The central limit theorem needs the variance to exist: with a tail index $\alpha\le2$ it does not and $s/\sqrt N$ means nothing; with $2<\alpha\le4$ the estimate $s$ itself does not settle. Diagnose with the running estimate (jumps), the largest term's share of the sum, and a tail fit; then bound, transform, or report a quantile. Zero events in $N$ trials is not probability zero: $p\le1-(1-C)^{1/N}\approx3/N$ at $C=95\,\%$. Record the generator, the seed and how parallel streams are split; a rerun from seed and commit reproduces the number, and reruns from other seeds scatter by $u_{samp}$, which is the check on the error estimate itself.
7. **Combine and hand over.** $u_{num}=\sqrt{u_{disc}^2+u_{iter}^2+u_{round}^2+u_{samp}^2}$ goes into the `u_num` column of the result record with the method and the seed or commit, to two significant digits (`config.sig_figs` does not apply to a value that has an uncertainty). Test tolerances follow from it: an assertion compares $\lvert\text{actual}-\text{expected}\rvert$ with $k\,u$, where $u$ comes from the budget and $k$ is stated.

## The rigor standard

- **Order: code verification, then solution verification, then validation.** A comparison with experiment made on unverified numerics can pass because two errors cancel.
- **"Converged" is a table, not a word**: at least three levels, the observed order, its agreement with the formal order, and the resulting error estimate.
- **The observed order is reported as found.** Grids are refined systematically (same topology, same ratio), and no level is dropped to improve $\hat p$.
- **A residual, a step size and an error are three different quantities**; the tolerance sensitivity is shown, not asserted.
- **Every Monte Carlo number carries $N$, $N_{\mathrm{eff}}$, the seed and the argument that the variance is finite.**
- **Every tolerance in a test traces to a budget term.**

## Checkable output

End with a **convergence table** and the **numerical-error budget** it supports; the last line is what enters the result record.

```
CODE VERIFICATION  manufactured u_m = sin(πx)·e^(−t), every term exercised; formal order p_f = 2
h       ‖e‖₂      p̂      ‖e‖∞      p̂
1/16    3.10e-3   —      4.52e-3   —
1/32    7.90e-4   1.97   1.16e-3   1.96
1/64    1.98e-4   2.00   2.92e-4   1.99    ✓ observed = formal, both norms

SOLUTION VERIFICATION  quantity C_d (dimensionless); r = 2; residuals driven to 1e-10; p_f = 2
GRID         h/L    C_d       DIFFERENCE
3 (coarse)   0.04   0.99226   ε₃₂ = 0.01664
2            0.02   0.97562   ε₂₁ = 0.00388
1 (fine)     0.01   0.97174
R = ε₂₁/ε₃₂ = 0.23 (monotone)   p̂ = 2.10 → capped at 2   C_d,ext = 0.97045   GCI₂₁ = 0.0016 (F_s = 1.25)

NUMERICAL-ERROR BUDGET
SOURCE           ESTIMATE   HOW OBTAINED
discretisation   0.0014     GCI₂₁ / 1.15 (one-sided conversion)
iteration        3e-7       tolerance tightened 1e-8 → 1e-10 on grid 1
round-off        2e-12      binary64 against a 34-digit reference on grid 3
sampling         —          deterministic solver
u_num = 0.0014  →  result record: C_d = 0.9717, u_num = 0.0014, method "3-grid GCI", commit recorded
```

A result with a missing level, an unexplained order or an empty budget line is not verified. Mandatory under both profiles for any number produced by a discretisation, an iteration or a sampler; under `pure` the formal order is proved or cited per [mathematical-rigor](../mathematical-rigor/SKILL.md).

## Anti-patterns (reject in review)

- **A magic-epsilon test tolerance** (`1e-6`, `1e-9`) with no budget behind it; or comparing floating-point results with `==`.
- **A single-grid answer**, or two grids with $F_s=1.25$.
- **"Converged" without an order**: refined until the printed digits stopped changing, or a residual drop quoted as the error.
- Reading a small step $\lVert x_{k+1}-x_k\rVert$ as a small error on a slowly contracting iteration.
- Richardson extrapolation on oscillatory or diverging levels, or an extrapolated value reported as if computed.
- Grid levels chosen, or dropped, until $\hat p$ matched the formal order.
- Trusting 16 printed digits from an ill-conditioned evaluation; naive summation of a long, mixed-sign series.
- $s/\sqrt N$ on a heavy-tailed or autocorrelated sample; an unseeded run; "zero failures" reported as zero probability.
