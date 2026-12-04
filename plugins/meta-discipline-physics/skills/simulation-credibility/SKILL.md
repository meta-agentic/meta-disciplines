---
name: simulation-credibility
description: "Use whenever a simulation result is offered as evidence about the real system — a fluid, structural, thermal or dynamics model prediction, a 'validated model' claim, a comparison of simulation with test data, or a prediction beyond the conditions that were tested. Enforces verification before validation, the ASME V&V 20 comparison (E = S − D against the validation uncertainty u_val, giving an interval for the model error), model-form error carried apart from sampling error, an explicit validation domain with extrapolation flagged, and the NASA Standard 7009A credibility factors reported one by one. Emits a validation ledger; a verdict outside the validation domain can only escalate."
---

# Simulation Credibility

The discipline of deciding how far a simulation may be believed about the real system. Two questions are kept apart. **Verification** asks whether the equations are solved right: mathematics, owned by the math pack's `numerical-verification`. **Validation** asks whether they are the right equations for the intended use: physics, settled only by comparison with experiment. A model is never "validated" in general; it is validated for a quantity, to a stated uncertainty, over a stated domain.

[model-building-and-approximation](../model-building-and-approximation/SKILL.md) states *a priori* where a model should hold; this skill tests it against data and puts a number on what the model form itself costs. The data's uncertainty comes from [experimental-method-and-error-analysis](../experimental-method-and-error-analysis/SKILL.md), the propagation of input uncertainties and the result record from the math pack's `measurement-uncertainty`.

## Method

1. **Fix the intended use, the quantities of interest and the requirement first.** Name the decision the simulation informs, the quantity it must predict, and the model error that decision tolerates. The requirement is written before the comparison is seen (ASME V&V 10 sets it in the validation plan), and the effort scales with the consequence of being wrong.
2. **Verify before validating.** Code verification and solution verification give $u_{num}$ (math pack: `numerical-verification`). A comparison with data made on unverified numerics can agree because a discretisation error cancels a model error; such agreement is worth nothing at the next grid.
3. **Build the validation comparison (ASME V&V 20).** At each validation point, the simulation value $S$ and the experimental value $D$ of the same quantity, defined and post-processed the same way and in the same units (`config.units`), give the comparison error $$E=S-D=\delta_{model}+\delta_{num}+\delta_{input}-\delta_D,$$ where $\delta_{input}$ is the error from the simulation's measured inputs (boundary conditions, properties, geometry) and $\delta_D$ the error of the data. The three errors other than $\delta_{model}$ are known only through their standard uncertainties, which combine into the validation uncertainty $$u_{val}=\sqrt{u_{num}^2+u_{input}^2+u_D^2}$$ when independent. Get $u_{input}$ by propagating the input uncertainties through the model (sensitivity coefficients or Monte Carlo, `measurement-uncertainty`), and $u_D$ from the experiment's own ledger. When $S$ and $D$ share a measured variable, the shared error partly cancels in $E$: propagate both through one data-reduction equation instead of adding in quadrature.
4. **Read the result as an interval for the model error.** $$\delta_{model}\in\left[E-k\,u_{val},\;E+k\,u_{val}\right],$$ at $k=1$ a standard interval and at $k=2$ about 95 % for near-Gaussian errors. If $\lvert E\rvert\gg u_{val}$, then $\delta_{model}\approx E$: sign and size are resolved, and they say what to improve. If $\lvert E\rvert\le u_{val}$, the model error is below the resolution of the comparison: the model is validated *to within* $u_{val}$, which is a weak statement when $u_{val}$ is large and can be strengthened only by reducing $u_{val}$. Compare the interval with the requirement of step 1.
5. **Carry model-form error apart from sampling error.** $u_{model}$ is systematic and epistemic: it does not shrink with more Monte Carlo samples, more ensemble members, a finer grid or more repetitions; only a better model or better validation data reduce it. In the result record it has its own column, `u_model`, never merged into the statistical or numerical terms. For a prediction, either correct the value by the estimated $E$ and carry $u_{model}=u_{val}$ (the uncertainty of the correction), or leave it uncorrected and carry $u_{model}=\sqrt{E^2+u_{val}^2}$; say which convention is used. The spread of an ensemble of one model measures input and sampling variability, not model form; the spread across several models is at most a lower bound on it.
6. **Map the validation domain and flag extrapolation.** The validation points span a region in the space of conditions, best expressed in the dimensionless groups that govern the physics (math pack: `dimensional-analysis`). Inside it, $E$ and $u_{val}$ are interpolated between points, with the interpolation stated. Outside it there is no empirical bound on $\delta_{model}$, and a regime change (see the regime of validity in [model-building-and-approximation](../model-building-and-approximation/SKILL.md)) can make it arbitrarily large. **A verdict outside the validation domain can only escalate**: it moves toward more caution (an unvalidated prediction, a widened $u_{model}$ with its physical argument, new validation data, a human decision), never toward acceptance. Data used to calibrate a parameter are spent: they cannot also validate. Build the evidence bottom-up where the full system cannot be tested: unit problems, then benchmarks, then subsystems.
7. **Report credibility factor by factor (NASA Standard 7009A, the *Standard for Models and Simulations*).** Eight factors, each on a level from 0 to 4: for the model's development, data pedigree, verification and validation; for its use, input pedigree, uncertainty characterization and results robustness (sensitivity of the result to the inputs and assumptions); as supporting evidence, the model's history of use and its process and product management. Report the profile, never an average: the weakest factor bounds the claim.

## The rigor standard

- **"Validated" names four things**: the quantity, the uncertainty $u_{val}$, the domain, and the requirement it was held against.
- **Every validation point shows $S$, $D$, $E$ and the three terms of $u_{val}$**; an overlay plot is not a comparison.
- **$u_{num}$ is on the page before $E$ is interpreted.**
- **Model-form error has its own column** and is never reduced by sample size.
- **The application point is located relative to the validation domain**, and an extrapolation is labelled as one.
- **Calibration data and validation data are disjoint**, and the split is stated.
- **Digits follow the uncertainty**: $u$ to two significant digits, the value to the same decimal place; `config.sig_figs` only caps values with no stated uncertainty.

## Checkable output

End with a **validation ledger**: the intended use and requirement, the domain, one row per validation point, the prediction with its separated terms, and the credibility profile.

```
INTENDED USE   size a pump from the pressure drop Δp; requirement |δ_model| ≤ 5 % of D, fixed before the comparison
DOMAIN         Re ∈ [2.0e4, 1.0e5], smooth wall, water; none of these data used for calibration

POINT (Re)  S (kPa)  D (kPa)  E = S−D  u_num  u_input  u_D    u_val  δ_model, k = 2 (% of D)  VERDICT
2.0e4       1.82     1.80     +0.02    0.010  0.020    0.020  0.030  [−2.2, +4.4]             ✓ within requirement; |E| < u_val
5.0e4       9.10     8.95     +0.15    0.05   0.10     0.09   0.14   [−1.5, +4.9]             ✓ marginal
1.0e5       32.3     30.1     +2.2     0.15   0.35     0.30   0.48   [+4.1, +10.5]            ✗ |E| ≫ u_val: δ_model ≈ +7 %
4.0e5       345      —        —        1.6    3.8      —      —      no data                  OUTSIDE DOMAIN → escalate

PREDICTION     Re = 8.0e4 (inside, between 5.0e4 and 1.0e5): Δp = 21.5 kPa
               u_num 0.10 · u_input 0.25 · u_model 1.2 (uncorrected, √(E² + u_val²), E interpolated ≈ +5.5 %)
               → u_c = 1.3 kPa, dominant: model form; requirement not met above Re ≈ 5e4
CREDIBILITY    data pedigree 3 · verification 3 · validation 2 · input pedigree 3 · uncertainty characterization 2
(level 0–4)    results robustness 2 · history of use 1 · process and product management 2   → weakest: history of use
```

In the shared result record $u_{input}$ is the root-sum-square of the input terms, entered under `u_A` and `u_B` by how each was evaluated, beside `u_num` and `u_model`. Mandatory under **both** profiles whenever a simulated number supports a claim about the real system: under `applied` the ledger is the deliverable; under `pure` it is the model's one contact with data.

## Anti-patterns (reject these in review)

- **"Validated" with no $E$ and no $u_{val}$**, or agreement judged from an overlay plot.
- **Tuning the model to a data set and then validating against the same data.**
- **Validation before verification**: agreement that rests on cancelling numerical and model errors.
- **$\lvert E\rvert\le u_{val}$ read as "the model is correct"** when $u_{val}$ is large enough to hide the error that matters.
- **Model-form error folded into a statistical error bar**, or an ensemble spread quoted as the total uncertainty.
- **An in-domain verdict carried outside the domain**, or an extrapolation not labelled as one.
- **A pass decided outside the validation domain.** There a verdict escalates; it does not accept.
- **One averaged credibility score** that hides a factor at level 0 or 1.
- **$S$ and $D$ that are not the same quantity** (different averaging, location, filtering or units).
