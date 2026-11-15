# 0002: Agents reach the plant only through MCP tools

**Context.** Agents are evaluated on what they work out from observations (AmmoniaSim ADR 0005). Real deployments
would also give agents tools, not simulator internals.
**Decision.** Code in `sandbox/agents/` calls tools in `sandbox/mcp/` only. Only `sandbox/mcp/` imports `ammsim`,
and only `sandbox/scoring/` reads `key/`.
**Consequences.** Any simulated system can later be replaced by a real API behind the same tool.
`tests/test_boundary.py` fails on a forbidden import or a path into `key/`.
