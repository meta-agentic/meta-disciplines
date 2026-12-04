---
name: measurement-uncertainty
description: "Use whenever a measured, estimated or computed value needs an uncertainty — building an uncertainty budget, propagating uncertainty through a model, combining correlated inputs, choosing a coverage factor, deciding between the linear law and Monte Carlo, or reviewing a ± someone else reported. Enforces the JCGM 100 (GUM) method: a measurement model, Type A and Type B evaluation with the right divisors, sensitivity coefficients, covariance terms, combined standard uncertainty, Welch–Satterthwaite degrees of freedom, expanded uncertainty from Student-t, JCGM 101 Monte Carlo where linearisation fails, JCGM 102 for several outputs, and digits set by the uncertainty. Owns uncertainty propagation for the pack; emits an uncertainty budget and a result record."
---

# Measurement Uncertainty

The discipline of stating how far a number can be trusted. A value without an uncertainty cannot be compared with another value, with a requirement, or with a theory: the comparison needs a scale, and the uncertainty is that scale. The method is the one metrology agreed on, the *Guide to the Expression of Uncertainty in Measurement* (JCGM 100) with its Monte Carlo (JCGM 101) and multivariate (JCGM 102) supplements, applied to any value that comes from a measurement, an estimate or a simulation.

This skill **owns propagation for the whole pack**. [dimensional-analysis](../dimensional-analysis/SKILL.md) keeps the first-order quadrature as a quick check and hands over everything else; [numerical-verification](../numerical-verification/SKILL.md) supplies the numerical term $u_{num}$; the physics pack's `simulation-credibility` supplies the model-form term $u_{model}$, and its `experimental-method-and-error-analysis` decides which inputs enter and why. Estimator and interval semantics stay with [probability-and-statistics](../probability-and-statistics/SKILL.md).

## Method

1. **Define the measurand and write the measurement model.** $Y=f(X_1,\dots,X_N)$, with every influence as an input, including corrections whose estimate is zero but whose uncertainty is not. Apply each known correction to the value first: a known bias is corrected, never folded into the uncertainty (JCGM 100 §3.2). The estimate is $y=f(x_1,\dots,x_N)$.
2. **Type A evaluation: from repeated observations.** For $n$ independent observations $q_k$ with mean $\bar q$: $$s^2(q_k)=\frac{1}{n-1}\sum_{k=1}^{n}(q_k-\bar q)^2,\qquad u(x_i)=s(\bar q)=\frac{s(q_k)}{\sqrt n},\qquad \nu_i=n-1.$$ Autocorrelated readings are not $n$ independent observations: use the effective number, or batch means.
3. **Type B evaluation: from any other knowledge.** A certificate quoting $U$ with coverage factor $k$ gives $u=U/k$. Limits $\pm a$ with no further knowledge are a rectangular distribution, $u=a/\sqrt3$; values near the centre more likely than near the limits, triangular, $u=a/\sqrt6$; a quantity cycling sinusoidally between the limits, U-shaped (arcsine), $u=a/\sqrt2$; a digital resolution $\delta x$ is rectangular of half-width $\delta x/2$, $u=\delta x/\sqrt{12}$. Degrees of freedom follow from how well $u$ itself is known, $\nu_i\approx\tfrac12\,[\Delta u(x_i)/u(x_i)]^{-2}$ (25 % doubt gives $\nu_i=8$); hard limits give $\nu_i=\infty$. A and B name the *evaluation*, not the nature of the effect: both yield a standard deviation and combine by the same law.
4. **Sensitivity coefficients.** $c_i=\partial f/\partial x_i$ at the estimates, analytically (`config.cas`) or numerically as $c_i\,u(x_i)\approx\tfrac12\,[f(x_i+u(x_i))-f(x_i-u(x_i))]$. Every product $c_i\,u(x_i)$ carries the unit of $y$: a units check on the whole budget.
5. **Combine, with the covariances.** The law of propagation of uncertainty (JCGM 100 eq. 13): $$u_c^2(y)=\sum_{i=1}^{N}c_i^2\,u^2(x_i)+2\sum_{i=1}^{N-1}\sum_{j=i+1}^{N}c_i\,c_j\,u(x_i,x_j),\qquad u(x_i,x_j)=r(x_i,x_j)\,u(x_i)\,u(x_j),$$ in matrix form $u_c^2=\mathbf c^{\top}\mathbf U_x\,\mathbf c$. Inputs that share an instrument, a reference standard, a correction or a fit are correlated: estimate $u(x_i,x_j)$ from paired observations, $s(\bar q,\bar r)=\frac{1}{n(n-1)}\sum_k(q_k-\bar q)(r_k-\bar r)$, or make the shared influence an explicit input so that the remaining ones are independent. For $Y=c\prod_i X_i^{p_i}$ with independent inputs, $[u_c(y)/y]^2=\sum_i p_i^2\,[u(x_i)/x_i]^2$.
6. **Several outputs (JCGM 102).** For $\mathbf Y=\mathbf f(\mathbf X)$ with Jacobian $\mathbf C_x$ ($m\times N$): $$\mathbf U_y=\mathbf C_x\,\mathbf U_x\,\mathbf C_x^{\top}.$$ Report the full covariance (or the correlation matrix): outputs that share inputs are correlated, and any later use of them needs the off-diagonal terms. The coverage region is the ellipsoid $(\boldsymbol\eta-\mathbf y)^{\top}\mathbf U_y^{-1}(\boldsymbol\eta-\mathbf y)\le k_p^2$, with $k_p^2$ the $\chi^2_m$ quantile for a Gaussian output ($k_p=2.45$ for $m=2$, $p=0.95$), not $k=2$ per axis.
7. **Effective degrees of freedom (Welch–Satterthwaite, JCGM 100 G.4).** For independent components, $$\nu_{\mathrm{eff}}=\frac{u_c^4(y)}{\displaystyle\sum_{i=1}^{N}\frac{c_i^4\,u^4(x_i)}{\nu_i}},$$ truncated to an integer; $\nu_{\mathrm{eff}}=\infty$ when every component has infinite degrees of freedom.
8. **Expanded uncertainty.** $U=k\,u_c(y)$ with $k=t_p(\nu_{\mathrm{eff}})$ from Student's t at coverage probability $p$ (default $p\approx95\,\%$): $k=1.96$ as $\nu_{\mathrm{eff}}\to\infty$, $2.23$ at $\nu_{\mathrm{eff}}=10$, $2.57$ at $5$. The conventional $k=2$ presupposes many degrees of freedom and a near-Gaussian output; when one rectangular component dominates, 95 % coverage is $k=1.65$.
9. **Check the linear law; where it fails, use Monte Carlo (JCGM 101).** Steps 5–8 hold when $f$ is near-linear over a few $u(x_i)$ around each estimate: record the check (the second-order term $\tfrac12|\partial^2f/\partial x_i^2|\,u^2(x_i)$ against $|c_i|\,u(x_i)$, or an asymmetry between $f(x_i+u)-y$ and $y-f(x_i-u)$). The law fails at a stationary point ($Y=X^2$ at $x=0$ gives $u_c=0$, while for a Gaussian input the true standard deviation is $\sqrt2\,u^2(x)$ and the mean is shifted by $u^2(x)$), with large relative uncertainties in a quotient or a power, with one dominant non-Gaussian input, and near a physical bound. Then propagate distributions: assign each input the distribution its information supports (Gaussian for an estimate with $u$, scaled and shifted $t_{n-1}$ for a Type A mean, rectangular for bare limits, multivariate Gaussian for correlated inputs), draw $M$ seeded trials, evaluate $y_r=f(\mathbf x_r)$, and take the mean, the standard deviation and the coverage interval of the sample: probabilistically symmetric, or the shortest when the output is skewed. $M$ is at least $10^4/(1-p)$, or adaptive (JCGM 101 §7.9): add batches until twice the standard deviation of the mean of the batch results, for each of $y$, $u(y)$ and the two interval endpoints, is below the numerical tolerance $\delta$, half a unit of the last digit reported for $u(y)$. The linear result is validated when its interval endpoints agree with the Monte Carlo ones within $\delta$. When the model is too costly for Monte Carlo and only mildly non-linear, the unscented transform ($2N+1$ sigma points) gives the mean and covariance, not a distribution, so its coverage still rests on a Gaussian assumption.
10. **Report: the uncertainty sets the digits (JCGM 100 §7.2).** Give $u$ to **two significant digits** and round the value to the **same decimal place**; carry guard digits until then. Concise forms: `1.234 5(12) m` (standard uncertainty on the last digits) or `1.234 5 m ± 0.002 4 m (k = 2, p ≈ 95 %)`. Say whether the figure after ± is $u_c$ or $U$, and give $k$, $p$ and $\nu_{\mathrm{eff}}$. `config.sig_figs` is a display cap for values with no stated uncertainty; it never sets the precision of one that has.

## The rigor standard

- **Every reported value carries a standard uncertainty** $u$, a standard deviation in the unit of the value, with its basis (`TYPE_A` · `TYPE_B` · `NUMERICAL` · `MODEL_FORM`) and its degrees of freedom.
- **$U$ never travels without $k$ and $p$**, and $k$ comes from $\nu_{\mathrm{eff}}$ or is stated as given.
- **Independence is argued, not assumed.** Each pair of inputs is either shown independent (separate instruments, separate references) or carries its covariance.
- **The linear law is used only with its linearity check recorded**; a Monte Carlo result carries its seed, $M$ and numerical tolerance.
- **The budget is arithmetic a reviewer can redo**: the squared contributions sum to $u_c^2$, and the dominant term is named.
- **Digits come from $u$**, never from a fixed significant-figure count.

## Checkable output

End with an **uncertainty budget** and the **result record**. The record is the one reporting row every ledger in the math and physics packs shares: quantity · value · unit · $u_A$ · $u_B$ · $u_{num}$ · $u_{model}$ · $u_c$ · $\nu_{\mathrm{eff}}$ · $k$ · $U$ · $p$ · method · seed/commit · dominant term. $u_A$ and $u_B$ are the root-sum-squares of the Type A and Type B contributions $c_i\,u(x_i)$; $u_{num}$ comes from [numerical-verification](../numerical-verification/SKILL.md) and $u_{model}$ from the physics pack's `simulation-credibility`; $u_c^2=u_A^2+u_B^2+u_{num}^2+u_{model}^2$ plus any covariance terms.

```
MEASURAND  g = 4π²L/T²   (L and T from separate instruments: independent)
INPUT         x_i         u(x_i)      BASIS (how evaluated)               ν_i   c_i          c_i·u(x_i)     SHARE OF u_c²
L             0.99300 m   0.00029 m   B: tape limits ±0.5 mm, rect. a/√3  ∞     +9.87 s⁻²    0.0028 m/s²    11 %
T (repeat.)   2.00030 s   0.00080 s   A: s/√n, n = 10                     9     −9.80 m/s³   0.0078 m/s²    84 %  ← dominant
T (timer)     —           0.00020 s   B: certificate U = 0.4 ms, k = 2    ∞     −9.80 m/s³   0.0020 m/s²     5 %
LINEARITY  2nd-order/1st-order = 1.5·u(T)/T ≈ 6·10⁻⁴ ✓  → linear law (JCGM 100 §5)

RESULT RECORD
QUANTITY  VALUE   UNIT  u_A     u_B     u_num  u_model  u_c     ν_eff  k     U      p     METHOD  SEED/COMMIT  DOMINANT
g         9.7976  m/s²  0.0078  0.0035  —      —        0.0086  12     2.18  0.019  95 %  linear  —            T repeatability
→ g = 9.7976(86) m/s²  =  (9.798 ± 0.019) m/s²  (k = 2.18, ν_eff = 12, p ≈ 95 %)
```

A `—` is a term that does not apply (here a closed-form model: no solver, no simulation), never one that was not evaluated. A value ships only when its row is complete. Under the `applied` profile the budget and the record are mandatory for every reported number; under `pure` they back any numerical claim the argument rests on.

## Anti-patterns (reject in review)

- A bare number; or a ± with no statement of whether it is $u_c$ or $U$, and no $k$ and $p$.
- A half-width used as a standard uncertainty (the $\sqrt3$ forgotten), or a certificate's $U$ used as $u$ (the $k$ forgotten).
- "Assumed independent" for inputs that share an instrument, a reference or a fit, with the covariance term dropped.
- $k=2$ by reflex with $\nu_{\mathrm{eff}}$ small, or with one rectangular term dominating.
- The linear law at a stationary point or with large relative uncertainties; a Monte Carlo run with no seed, no $M$ and no tolerance.
- Digits from a fixed significant-figure count: `9.79757768 ± 0.0086`, or an uncertainty quoted to five digits.
- A known bias left in the value and "covered" by enlarging the uncertainty.
- Averaging more readings to shrink a Type B term: repetition on the same instrument does not reduce its calibration uncertainty.
- Counting an effect twice: a scatter that already contains it, plus a separate Type B term for it.
