# PlantAgentSandbox v0.1 plan and status

Milestones are ticked only when their tests pass, with the commit that delivered them.

- [ ] 0. Scaffold: pyproject with AmmoniaSim pinned, `sandbox/` packages, docs, ADRs 0001-0004. `pytest` runs and
      a short AmmoniaSim run (tests/fixtures) generates in the test session. `tests/test_boundary.py` fails on any
      `ammsim` import outside `sandbox/mcp/` and any read of `key/` outside `sandbox/scoring/`.
- [ ] 1. Data model: ISO 14224 asset graph for the AmmoniaSim loop (equipment taken from its `tags.csv` and
      PROCESS_DESCRIPTION.md); every tag mapped to an `asset_id`; schemas for events, work orders, parts, documents,
      approvals and the case file. `test_datamodel.py`
- [ ] 2. Simulated systems: CMMS (work orders, history, crews), parts inventory with lead times, document store of
      failure modes (symptoms → causes → fixes) for each equipment class in the loop. `test_systems.py`
- [ ] 3. MCP servers: historian (wraps `ammsim.historian.Historian`, reads capped at `now()`), asset graph, CMMS,
      inventory, documents, control. Control tools only create pending approvals. `test_mcp.py`
- [ ] 4. Monitoring, Diagnosis and Planning agents plus the CLI approval inbox. Done when these AmmoniaSim faults
      run end to end, unscripted, and beat a no-agent baseline: `cooler_fouling` (plan a clean),
      `valve_stiction` (plan a valve repair), `level_transmitter_bias` (calibrate, no process work order).
      `test_agents_e2e.py` (slow)
- [ ] 5. Parts, Field copilot, Reporting and Supervisor agents; case file shared across agents; LLM call recording
      and exact replay. `test_replay.py`
- [ ] 6. Scoring against the answer key: detection lead time, diagnosis accuracy, false alarm rate, production and
      $ avoided, approvals per day. `test_scoring.py`
- [ ] 7. Viewer: agent activity feed, approval inbox, value ledger, next to AmmoniaSim's trends. Manual check at 600x
      replay.

## Upstream requests (AmmoniaSim)
- Recycle and makeup compressor degradation: fouling (head and efficiency drift) and bearing wear, with vibration
  tags. Rotating equipment is the core of the service story.
- True live mode that accepts approved setpoint changes while running (today `replay` streams a finished run).
- Urea unit and the front end (reformer, shift, CO2 removal, methanator).

## Open questions
- Audience: client workshop, annual meeting showpiece or standing sandbox.
- Approved LLM endpoint and model tiers (escalate hard cases to the most capable model).
- Align the asset graph and tag naming with Cordant's data model?

## Later
- Gas-field supply, emissions accounting, economics and shocks.
- Multi-plant tournament with a leaderboard.
