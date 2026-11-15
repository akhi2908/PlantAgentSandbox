# 0005: The historian MCP server owns a simulated clock

**Context.** `ammsim replay` advances `now()` with wall-clock time, so how much data an agent sees would depend on
LLM latency, and runs could not be replayed exactly.
**Decision.** The sandbox loads each run with `ammsim replay --speed 0`. The historian MCP server keeps a simulated
clock, advanced by the run driver, and passes it as `end=` on every `Historian` read. `latest` is built from
`query`, because `Historian.latest()` takes no `end`.
**Consequences.** Runs are reproducible regardless of LLM speed. No read may bypass the clock; `test_mcp.py`
checks that nothing after the clock is returned. If AmmoniaSim gains a live mode, the clock moves behind it.
