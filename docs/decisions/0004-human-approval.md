# 0004: Human approval for anything that changes how equipment runs

**Context.** Clients will not let agents change equipment unsupervised, and the demo has to show where people stay
in control.
**Decision.** Setpoint and mode changes, and work orders that stop equipment, go to a pending-approval queue with
the evidence, alternatives and $ impact. Parts orders under a configured $ limit are the only automatic writes.
**Consequences.** Approvals per day is a scored metric. The approval decision and its outcome are recorded in the
case file, so agents can learn from them.
