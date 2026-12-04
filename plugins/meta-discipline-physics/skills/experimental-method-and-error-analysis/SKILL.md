---
name: experimental-method-and-error-analysis
description: "Use whenever a claim rests on measured data — reporting a lab result, fitting a model to points, comparing theory against experiment, or reviewing someone's number. Enforces the discipline of the bench: a measurement model, statistical vs systematic errors combined honestly, calibrated systematics, a least-squares/χ² fit with reduced χ²≈1, and theory–data agreement stated as an nσ discrepancy against the combined error. Emits a measurement & error ledger; a number without stat and sys errors is not a measurement."
---

# Experimental Method & Error Analysis

The discipline that turns a reading on a dial into a defensible number with an honest error bar. A result is not "measured" because an instrument displayed it — it is measured when the chain from raw signal to reported value is modeled, its statistical and systematic errors are separated and bounded, and its distance from theory is stated in units of its own uncertainty.

## Method

1. **Write the measurement model.** State what is *directly* measured (a time, a voltage, a count) versus what is *inferred*, and the explicit chain $Y=f(x_1,\dots,x_n)$ linking them. Every $x_i$ needs its own error; the model is what makes the budget auditable.
2. **Separate statistical from systematic.** Statistical error is the scatter of repeated measurement — it shrinks as $\sigma_{\bar x}=\sigma/\sqrt N$ with repetition. Systematic error is a shared bias (offset, gain, drift, background) that repetition does *not* average away; it must be bounded by calibration and method, never by taking more data. Carry the two as separate columns, $\sigma_{stat}$ and $\sigma_{sys}$.
3. **Calibrate and bound the systematics.** For each systematic — zero offset, gain/scale, time or thermal drift, background/dark rate — either correct it against a reference standard or bound its residual. A systematic you cannot correct becomes a $\sigma_{sys}$ contribution; an uncalibrated instrument yields no measurement.
4. **Design the error budget, then propagate.** Rank the inputs by contribution and identify the *dominant* term — effort goes where the budget is largest, not where measuring is easy. The propagation mechanics are owned by the math pack's `measurement-uncertainty` (sensitivity coefficients, covariance terms, Type A and Type B evaluation, effective degrees of freedom, coverage factor, Monte Carlo where the model is not near-linear) — defer to it; `dimensional-analysis` keeps the first-order quadrature $\sigma_f^2=\sum_i(\partial f/\partial x_i)^2\sigma_i^2$ as the quick check. This skill owns *which inputs enter and why*. Two further terms enter when the number passed through a computation or a model: the numerical uncertainty $u_{num}$ of the data reduction (fit optimiser, quadrature, simulation used in the analysis; math pack: `numerical-verification`) and the model-form uncertainty $u_{model}$ of the measurement model or of a simulation it relies on ([simulation-credibility](../simulation-credibility/SKILL.md), with the leading neglected term from [model-building-and-approximation](../model-building-and-approximation/SKILL.md)).
5. **Fit by least squares / $\chi^2$.** For a model with $p$ parameters over $N$ points, minimize $\chi^2=\sum_i (y_i-f(x_i))^2/\sigma_i^2$ over $\nu=N-p$ degrees of freedom. The reduced $\chi^2_\nu=\chi^2/\nu$ is the goodness signal: $\approx1$ is a good fit; $\gg1$ means the model underfits *or* the errors are underestimated; $\ll1$ means the errors are overestimated (or overfitting). Report $\chi^2/\mathrm{dof}$, not just the parameters.
6. **State theory–data agreement as $n\sigma$.** Never eyeball "close." Compute $n=|Y_{meas}-Y_{theory}|/\sigma_{comb}$ where $\sigma_{comb}=\sqrt{\sigma_{stat}^2+\sigma_{sys}^2+u_{num}^2+u_{model}^2}$ (stat $\oplus$ sys $\oplus$ numerical $\oplus$ model form; the last two are zero only when shown to be). The hypothesis-test machinery for what $n$ means lives in `probability-and-statistics` — defer to it; report the number and its verdict.
7. **Take the digits from the uncertainty, then guard against bias.** Each uncertainty is given to two significant digits and $Y$ is rounded to the same decimal place (`measurement-uncertainty`); `config.sig_figs` is a display cap for values with no stated uncertainty and never sets the precision of a measurement. Pre-register cuts and, where a "right answer" is anticipated, blind the analysis so the expected value cannot steer the choices — confirmation bias is a systematic too.

## The rigor standard

- **A number is "measured $X=\dots$" only with three parts:** $\sigma_{stat}$, $\sigma_{sys}$, and a stated agreement level. Any one missing and it is a reading, not a measurement.
- **Statistical and systematic errors are never merged before their sources are stated** — they combine differently and one cannot be beaten down by more data.
- **A number that passed through a computation or a model carries $u_{num}$ and $u_{model}$**, or the stated reason each is negligible; neither is reduced by more data.
- **Every fit reports $\chi^2/\mathrm{dof}$ and its degrees of freedom**; a fit without a goodness statistic is a drawn curve, not a test.
- **Agreement is a computed $n\sigma$ against the combined error**, with the sign of any tension noted — not "consistent within errors" by inspection.
- **The calibration behind each systematic is named** (reference, method, or bound); "estimated" is not a calibration.

## Checkable output

End with a **measurement & error ledger** the reviewer can rerun. Columns: the quantity; its value with separate stat and sys errors and units; the numerical and model-form uncertainties; the method and calibration; the fit goodness; and the theory–data distance in $\sigma$. In the result record of the math pack's `measurement-uncertainty` these are the `u_A`, `u_B`, `u_num` and `u_model` columns (statistical errors are evaluated as Type A, calibrated systematics as Type B).

```
QUANTITY   VALUE ± σ_stat ± σ_sys (units)    u_num    u_model   METHOD / CALIBRATION            FIT (χ²/dof)   THEORY–DATA (nσ)
g          9.792 ± 0.021 ± 0.048 m/s²        —        0.007     pendulum, timing-gate calib.    1.1            0.3σ from 9.81 ✓
τ (decay)  2.1930 ± 0.0040 ± 0.0030 µs       0.0005   0.0010    counter, dead-time corrected    0.9            0.8σ from 2.1970 ✓
R (resist) 100.40 ± 0.10 ± 0.60 Ω            —        —         4-wire, lead+drift bounded      3.4 ⚠          4σ — underfit/σ low ✗
```

For $g$, `u_num` is `—` because the reduction is a closed form, and `u_model` bounds what the simple-pendulum model leaves out (the finite-amplitude term, up to $\theta_0^2/8$ in $g$ for $\theta_0\le0.1$ rad, taken as a rectangular bound because the amplitude of each run was not recorded; a term of known size is corrected, not carried); for $\tau$, `u_num` is the fit optimiser's tolerance and `u_model` the background shape. A `—` is a term shown not to apply, never one left unevaluated.

The `⚠`/`✗` row shows a failing fit ($\chi^2_\nu\gg1$ with a $4\sigma$ tension): the errors are underestimated or the model is wrong — resolve before shipping. This ledger is **mandatory under both `pure` and `applied` profiles** for any empirical claim; under `pure` it grounds a theory's one contact with data, under `applied` it is the deliverable.

## Anti-patterns

- Reporting a bare mean with no error, or a single $\sigma$ that silently mixes stat and sys.
- "Taking more data" to shrink a *systematic* — repetition kills $1/\sqrt N$ scatter only, never bias.
- Quoting $\chi^2_\nu\approx1$ as success while the error bars were inflated to make it so ($\ll1$ hidden).
- Declaring theory and data "agree" by eye, or dividing by $\sigma_{stat}$ alone instead of $\sigma_{comb}$.
- Digits unhitched from the uncertainty — $9.79312$ m/s² beside a $\pm0.048$ error, or a fixed significant-figure count deciding where a measurement is rounded.
- A fitted or simulated number with no $u_{num}$, or a model-form error hidden inside $\sigma_{stat}$.
- Choosing cuts after seeing the answer (un-blinded, un-pre-registered) so the expected value steers the result.

See also the math pack's `measurement-uncertainty` (propagation, budget and result record), `numerical-verification` ($u_{num}$), `dimensional-analysis` (units and the first-order check) and `probability-and-statistics` (hypothesis-test mechanics), [simulation-credibility](../simulation-credibility/SKILL.md) for $u_{model}$ when a simulation stands in the chain, [model-building-and-approximation](../model-building-and-approximation/SKILL.md) for what the fit is testing, and [limiting-cases-and-asymptotics](../limiting-cases-and-asymptotics/SKILL.md) for checking the theory value before comparison. Fit and propagate with the configured CAS (`config.cas`: sympy|sage|none).
