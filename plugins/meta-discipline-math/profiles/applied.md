# Profile: applied

Computation + sanity-checking bundle. Optimize for *a trustworthy number* with an audit trail.

- **Primary skills:** `dimensional-analysis` leads, with `measurement-uncertainty` for every uncertainty beyond its first-order check and `numerical-verification` for every computed number; `mathematical-rigor` backs derivations.
- **Every equation** passes a units check; **every number** carries units and an uncertainty.
- **Digits come from $u$**: the uncertainty is given to two significant digits and the value rounded to the same decimal place. `config.sig_figs` is a display cap for values with no stated uncertainty; it is never the precision rule.
- **Two independent checks** on each result: a limiting-case/asymptotic check and an order-of-magnitude (Fermi) cross-check.
- Symbolic steps verified with the configured `cas` when non-trivial.
- Output ends with an **uncertainty budget** and its **result record** (`measurement-uncertainty`: statistical, systematic, numerical and model-form terms, $u_c$, $k$, $U$), and the cross-checks performed.
