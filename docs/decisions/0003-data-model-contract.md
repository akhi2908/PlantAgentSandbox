# 0003: The data model is the contract

**Context.** Tags, alarms, work orders, parts and failure modes come from different systems, and agents must link
them to reason across them.
**Decision.** `sandbox/datamodel/` defines every record as a Pydantic model. Everything joins on `asset_id`, a node
in an ISO 14224 hierarchy (site → plant → system → equipment unit → subunit → maintainable item).
**Consequences.** Tool schemas are views of these models. A schema change needs an ADR and updated fixtures in the
same commit. Matching Cordant's data model is an open question (docs/PLAN.md).
