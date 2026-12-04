# meta-discipline-math

A first-party [meta-os](https://github.com/meta-agentic/meta-os) **skill pack** codifying the **advanced-mathematics discipline** — not a pile of math facts, but a *method + a standard of rigor* per branch that turns an agent into a competent mathematical practitioner (per `meta-os/systems/pack-strategy.md`, the *Quantitative rigor* wedge).

> A pack = a codified discipline: a repeatable **method** + a **standard of rigor** + **portability** across estates.

## Skills

| Skill | Discipline it codifies | Checkable output |
|-------|------------------------|------------------|
| [`mathematical-rigor`](skills/mathematical-rigor/SKILL.md) | Proof & definitional discipline — definitions-first, explicit quantifiers/assumptions, proof strategy selection, counterexample hunting, a claims ledger. | A proof a reviewer can verify line-by-line + a proved/cited/conjectured ledger. |
| [`dimensional-analysis`](skills/dimensional-analysis/SKILL.md) | Quantitative rigor — dimensional homogeneity, Buckingham π, Fermi estimation, first-order uncertainty propagation (the rest is handed to `measurement-uncertainty`), limiting-case checks. | A units-balanced derivation + order-of-magnitude cross-check + uncertainty budget. |
| [`hypercomplex-and-geometric-algebra`](skills/hypercomplex-and-geometric-algebra/SKILL.md) | Algebra selection & modeling — pick ℝ/ℂ/ℍ/𝕆/Clifford for a problem, quaternion rotations, geometric algebra, respecting Frobenius/Hurwitz constraints. | A justified algebra choice + a construction verified numerically (e.g. rotation vs. matrix). |
| [`calculus-and-analysis`](skills/calculus-and-analysis/SKILL.md) | Real/multivariable analysis — ε–δ limits, Taylor-with-remainder, series-convergence tests, uniform vs pointwise, and the legitimacy of interchanging limit operations. | A convergence & limit-interchange ledger (each operation justified by a named test/theorem). |
| [`linear-algebra`](skills/linear-algebra/SKILL.md) | Linear systems — subspaces & rank–nullity, factorization selection (LU/QR/Cholesky/eigen/SVD), invariants, conditioning & numerical stability. | A verification ledger: invariant/residual cross-checks + reported condition number. |
| [`probability-and-statistics`](skills/probability-and-statistics/SKILL.md) | Inference — probability space, distributions/moments, LLN/CLT conditions, estimator properties, honest hypothesis testing (power, effect size, multiplicity). | An assumptions & validity ledger — every conclusion tied to the assumptions it needs. |
| [`number-theory`](skills/number-theory/SKILL.md) | Integer claims — divisibility/Bézout, modular arithmetic/CRT, probable-vs-proved primality, continued-fraction approximation. | A claim + certificate ledger (proved / cited / witnessed / conjectured). |
| [`discrete-mathematics`](skills/discrete-mathematics/SKILL.md) | Counting & finite structure — bijection/double-count/incl–excl/pigeonhole, generating functions, graph theory. | A counting-verification ledger with a small-n enumeration cross-check on every closed form. |
| [`differential-equations`](skills/differential-equations/SKILL.md) | ODE/PDE — classify-first, existence/uniqueness, exact & numerical methods, stability/qualitative analysis. | A solution-verification ledger: back-substitution + qualitative/limit checks + uniqueness verdict. |
| [`abstract-algebra`](skills/abstract-algebra/SKILL.md) | Structure identification — recognize group/ring/field/module, verify axioms, use homomorphisms/quotients & classification theorems. | A structure & axiom ledger (axioms checked → consequences unlocked). |
| [`complex-analysis`](skills/complex-analysis/SKILL.md) | Holomorphic functions — Cauchy–Riemann, contour integration, residues, argument principle, conformal maps. | A contour-evaluation ledger with explicit arc-vanishing (ML/Jordan) justification. |
| [`geometry-and-trigonometry`](skills/geometry-and-trigonometry/SKILL.md) | Method & frame choice — synthetic/analytic/vector/transformational, trig toolkit, transformation invariants. | An invariant-check ledger (result confirmed by a coordinate-independent invariant + degenerate case). |
| [`experimental-design`](skills/experimental-design/SKILL.md) | Comparative studies designed before data — experimental units, Fisher's triad, design selection from heterogeneity, error strata, identifiability, a-priori sizing. | A dated design ledger: unit, randomization receipt, stratum/df table, sizing note, "generalizes to" clause. |
| [`statistical-inference`](skills/statistical-inference/SKILL.md) | From p-value to defensible claim — model mirrors design, distribution-matched likelihoods with dispersion gates, ranked residual diagnostics, estimation beside testing, declared multiplicity, ML/REML hygiene, evidence synthesis. | An inference ledger: every claim with its stratum, assumption checks, effect size + CI, multiplicity control. |
| [`multivariate-analysis`](skills/multivariate-analysis/SKILL.md) | Honest low-rank structure — centering as estimand, SVD with spectrum shown, predictive rank selection, declared biplot scaling, stability geometry with crossover gate, factor-analytic covariance, structured within-unit correlation. | A decomposition ledger: centering/scaling declared, rank chosen out-of-sample, boundary scan. |
| [`scientific-validation`](skills/scientific-validation/SKILL.md) | Design-to-inference validation of data-driven scientific claims — reconstruct the design (true replicates, error strata), require model ≡ design, check assumptions on residuals, bound the inference domain, verify reproducibility. | A validation ledger walking the whole chain + a typed claim graph (nodes/edges with verdicts, portable into any knowledge-graph store). |
| [`graph-drawing`](skills/graph-drawing/SKILL.md) | Graph layout as a discipline — classify the graph (planarity, direction, degree, density), pick the convention from the data's semantics, declare the aesthetic priority order, run the matching pipeline (topology–shape–metrics, Sugiyama, multilevel force/stress), respect the known bounds, preserve the mental map when animating. | A layout ledger: classification, chosen trade, pipeline with heuristic/guaranteed labels, and drawing metrics measured on the actual output. |
| [`measurement-uncertainty`](skills/measurement-uncertainty/SKILL.md) | How far a number can be trusted — measurement model, Type A / Type B evaluation, sensitivity coefficients, covariance, combined and expanded uncertainty (Welch–Satterthwaite, Student-t), Monte Carlo where linearisation fails, multivariate outputs, digits set by the uncertainty (JCGM 100/101/102). Owns propagation for the pack. | An uncertainty budget + the result record every ledger shares (statistical, systematic, numerical and model-form terms, $u_c$, $\nu_{\mathrm{eff}}$, $k$, $U$). |
| [`numerical-verification`](skills/numerical-verification/SKILL.md) | How much of a computed number is the computation's own error — manufactured solutions and observed order of accuracy, Richardson extrapolation and the grid convergence index, solver tolerances, floating point (conditioning, cancellation, compensated summation), Monte Carlo error and effective sample size. | A convergence table + a numerical-error budget giving $u_{num}$. |

**Routing map.** [`reference/curriculum-routing-map.md`](reference/curriculum-routing-map.md) lists the mathematics of a typical engineering and physics degree (14 areas, 93 topics), with the skill that covers each topic — in this pack or the companion physics pack — and, where none does, the authoritative source to fetch from instead of answering from memory.

## The three-part test (why this is a pack)

1. **Recognizable** — a working mathematician/physicist/engineer would call it "how we actually work" (define, prove or cite, sanity-check, choose the right structure).
2. **Portable** — parameterized by `pack.yaml` config (notation, CAS, display cap on significant figures, profile); welded to no single estate.
3. **Checkable** — every skill produces an output verifiable against the discipline's own standard (a proof checks; units balance; a rotation composes correctly).

## Configure

Set the pack's knobs in the instance's `.packs.yaml` `config:` block (see `config.example.yaml`). Skills read config-first and fall back to documented defaults.

```yaml
packs:
  meta-discipline-math:
    config:
      profile: applied      # pure | applied
      notation: latex       # latex | unicode | ascii
      cas: sympy            # sympy | sage | none
      sig_figs: 3           # display cap for values with no stated uncertainty
```

Profiles (`profiles/*.md`) are named rigor bundles: **pure** (proof-first) vs **applied** (computation + sanity-checking emphasis). `sig_figs` is a display cap for values with no stated uncertainty; where an uncertainty is stated it sets the digits (see `measurement-uncertainty`).

## Install in Claude

```text
/plugin marketplace add meta-agentic/meta-disciplines
/plugin install meta-discipline-math --marketplace meta-agentic/meta-disciplines
```

The skills are then available as `/meta-discipline-math:<skill>`, and Claude loads them on its own when a task matches. The same marketplace adds in the Claude app (Customize › Plugins › Add › Add marketplace).

In a meta-os instance, declare the pack in `.packs.yaml` with `install: plugin` (see the framework's `systems/packs.md`); no submodule is mounted and `scripts/packs.sh config meta-discipline-math` resolves the instance's values against the installed plugin.

## Provenance & license

First-party. MIT — see `LICENSE` and `PROVENANCE.md`. Public-safe by construction: no instance data.
