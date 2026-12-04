# Profile: applied

Computation + sanity-checking bundle. Optimize for *a trustworthy number* with an audit trail.

- **Primary skills:** the math pack's `dimensional-analysis` and this pack's `order-of-magnitude-estimation` and `experimental-method-and-error-analysis` lead; `simulation-credibility` joins them whenever a number comes from a simulation, with the math pack's `measurement-uncertainty` and `numerical-verification` behind every uncertainty.
- **Every equation** passes a units check (`config.units`); **every number** carries units and an uncertainty.
- **Digits come from $u$**: the uncertainty is given to two significant digits and the value rounded to the same decimal place. `config.sig_figs` is a display cap for values with no stated uncertainty; it is never the precision rule.
- **Two independent checks** on each result: a limiting/asymptotic case (`limiting-cases-and-asymptotics`) and an order-of-magnitude estimate.
- **Symmetry/conservation are used as shortcuts and cross-checks**, not just derivations.
- Symbolic steps verified with the configured `cas` when non-trivial.
- Output ends with the skill's **checkable ledger** plus an uncertainty budget and its result record (math pack: `measurement-uncertainty`), with the numerical and model-form terms in their own columns.
