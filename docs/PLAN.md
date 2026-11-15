# PlantAgentSandbox v0.1 plan and status

Milestones are ticked only when their tests pass, slow suite included, with the hash of the commit that delivered
the work. The tick goes in a follow-up commit, since a commit cannot name its own hash.

## Decisions taken in planning
- **Simulated clock (ADR 0005).** `ammsim replay --speed 0` loads the whole run at once. The historian MCP server
  keeps its own simulated clock and passes it as `end=` on every read, so what agents see does not depend on LLM
  latency. `latest` is built from `query`, because `Historian.latest()` takes no `end`.
- **Value is estimated, not measured (ADR 0006).** A generated run is fixed: approved actions do not change it.
  Value = how much earlier the agents detect and act than the baseline, times the loss rate implied by the answer
  key, priced with the cost figures in docs/references.md. Measured value waits for live mode upstream.

## Milestones
- [ ] 0. Scaffold: pyproject with AmmoniaSim pinned, `sandbox/` packages, docs including docs/references.md,
      ADRs 0001-0006 (0001-0004 written). `pytest` runs and a short AmmoniaSim run generates in the test session
      from the sandbox's own copy of the scenario (`tests/fixtures/short.yaml`; ammsim does not package its test
      fixtures). `tests/test_boundary.py` fails on any `ammsim` import outside `sandbox/mcp/` and any reference to
      `key/` or the ground truth files outside `sandbox/scoring/`: an AST scan of string literals and path joins,
      plus a runtime guard in the shared run-folder path helper.
- [ ] 1. Data model: ISO 14224 asset graph for the AmmoniaSim loop (equipment taken from its `tags.csv` and
      PROCESS_DESCRIPTION.md), including the maintainable items the faults name (H-583, TV-302, LT-501); every tag
      mapped to an `asset_id`; schemas for events, work orders, parts, documents, approvals and the case file.
      Sandbox ground truth in `scenarios/truth.yaml`: each AmmoniaSim fault type mapped to its `asset_id`, the
      expected action and the work order type. Read only by `sandbox/scoring/`. `test_datamodel.py`
- [ ] 2. Simulated systems: CMMS (work orders, history, crews), parts inventory with lead times, document store of
      failure modes (symptoms → causes → fixes) for each equipment class in the loop, including failure modes the
      simulator does not inject, so diagnosis is not a pick from its fault list. `test_systems.py`
- [ ] 3. MCP servers: historian (wraps `ammsim.historian.Historian` over a store loaded with `--speed 0`; every
      read capped at the simulated clock, ADR 0005), asset graph, CMMS, inventory, documents, control. Control
      tools only create pending approvals. `test_mcp.py`
- [ ] 4. LLM call recording and exact replay; case file shared across agents. Tests run from recordings with no
      network access. `test_replay.py`
- [ ] 5. Minimal scorer and no-agent baseline: detection lead time and diagnosis correctness against the answer
      key and `scenarios/truth.yaml`. `test_scoring.py`
- [ ] 6. Monitoring, Diagnosis and Planning agents plus the CLI approval inbox. Done when these AmmoniaSim faults
      run end to end, unscripted, and beat the no-agent baseline on the minimal scorer: `cooler_fouling` (plan a
      clean of H-583), `valve_stiction` (plan a repair of TV-302), `level_transmitter_bias` (calibration work
      order on LT-501, no process work order). Recordings from the slow run become fast-suite fixtures.
      `test_agents_e2e.py` (slow)
- [ ] 7. Parts, Field copilot, Reporting and Supervisor agents: parts ordered automatically only under the $
      limit, a field procedure for each planned job, a run report. `test_agents_e2e.py` (slow)
- [ ] 8. Full scoring: false alarm rate (operator actions and data artifacts in `demo.yaml` must not be reported
      as faults), production and $ avoided (estimated, ADR 0006), approvals per day reported with the acceptance
      rate, so rejecting useful proposals does not score well. `test_scoring.py`
- [ ] 9. Viewer: agent activity feed, approval inbox, value ledger, and trends drawn from the historian MCP tools
      (AmmoniaSim's `app/viewer.py` is not packaged, and importing it would break the boundary). Manual check:
      step the simulated clock through `demo.yaml`.

## Upstream requests (AmmoniaSim)
- Recycle and makeup compressor degradation: fouling (head and efficiency drift) and bearing wear, with vibration
  tags. Rotating equipment is the core of the service story.
- True live mode that accepts approved setpoint changes while running (today `replay` streams a finished run).
  Would let value be measured instead of estimated (ADR 0006).
- Urea unit and the front end (reformer, shift, CO2 removal, methanator).

## Open questions
- Audience: client workshop, annual meeting showpiece or standing sandbox. Sets the scope of milestone 9.
- Approved LLM endpoint and model tiers (escalate hard cases to the most capable model). Needed before milestone 4.
- Align the asset graph and tag naming with Cordant's data model? Needed before milestone 1.
- Does calibrating LT-501 need approval (LIC-501 must be bypassed while it is done)? Needed before milestone 6.

## Later
- Gas-field supply, emissions accounting, economics and shocks.
- Multi-plant tournament with a leaderboard.
