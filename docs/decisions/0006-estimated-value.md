# 0006: Value is estimated against the baseline, not measured

**Context.** AmmoniaSim generates a whole run up front. Approved actions cannot change the data, so production
and $ avoided cannot be observed.
**Decision.** Scoring estimates value: how much earlier the agents detect and correctly act than the no-agent
baseline, times the loss rate implied by the answer key, priced with the cost figures in docs/references.md.
**Consequences.** Value figures are labelled as estimates wherever they are shown. Every cost figure needs a source
in docs/references.md. Measured value waits for AmmoniaSim's live mode (upstream request in docs/PLAN.md).
