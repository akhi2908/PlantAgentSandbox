# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---


## 5. Update plan and architecture

* **State Updates:** Maintain the overarching plan in docs/PLAN.md. After completing a task from the plan, automatically update the `[ ]` checkbox to `[x]` in this file.
* **Diagram Sync:** Maintain the Mermaid diagram in docs/ARCHITECTURE.md. If you add a new service, database table, or major data flow, update the Mermaid diagram.
* **Code Style:** Python 3.12, type hints on public functions, Pydantic models for records, descriptive variable names. If a TypeScript UI is added later: functional components, strict types (no `any`).

Documentation and tracking (in the repo, so it versions with the code)

 - docs/ARCHITECTURE.md: the layers, the data model, the interfaces between packages (tool schemas, the case file, the approval queue), and where ground truth lives and why. It is updated in the same commit as any interface change.
 - docs/decisions/NNNN-title.md: short ADRs, each about 10 lines (context, decision, consequences). The first set:
   - 0001 separate repo; AmmoniaSim is a pinned dependency
   - 0002 agents reach the plant only through MCP tools
   - 0003 the data model is the contract; everything joins on asset_id
   - 0004 human approval for anything that changes how equipment runs
 - docs/PLAN.md: the milestone list as a checklist. Each item is ticked only when its tests pass, with the commit hash. Open questions and deferred work go in a "Later" section.
 - docs/references.md: every literature source (ISO 14224, failure-mode data, cost figures) and what it feeds.
 - CHANGELOG.md: one entry per milestone.

## 6. Project: PlantAgentSandbox

**What this is.** A working environment where AI agents run plant services on simulated data: monitor, diagnose,
plan, order parts, guide the field technician, report. Engineers approve anything that changes how equipment runs.
It shows Baker Hughes clients how agents could run operations. Simulated data only: no client or company data.

**Relationship to AmmoniaSim.** The plant is [AmmoniaSim](https://github.com/akhi2908/AmmoniaSim), installed as a
dependency pinned to a commit in `pyproject.toml`. This repo never copies or patches its code. Use its public
interface only: the `ammsim` CLI (`generate`, `replay`, `describe`), scenario YAML, the run folder, and
`ammsim.historian.Historian`. If the sandbox needs something the simulator lacks (a new fault, new tags, a new
unit), do not work around it here: add it to "Upstream requests" in docs/PLAN.md, and bump the pin once it lands.

**Commands.**
- Set up: `python3 -m venv .venv && .venv/bin/pip install -e ".[test]"`
- Fast tests (run before every commit): `.venv/bin/pytest`
- Slow end-to-end tests (run before ticking a milestone): `.venv/bin/pytest -m slow`
- Make a plant run: `.venv/bin/ammsim generate scenarios/<name>.yaml --out runs/<name>` then
  `.venv/bin/ammsim replay runs/<name> --speed 600 --db runs/<name>/live.sqlite`

**Layout.**
```
sandbox/datamodel/  asset graph (ISO 14224), tag map, events, work orders, parts, documents, case file
sandbox/systems/    simulated CMMS, parts inventory, document store
sandbox/mcp/        one MCP server per system; the historian server wraps ammsim's Historian
sandbox/agents/     monitoring, diagnosis, planning, parts, field copilot, reporting, supervisor
sandbox/approvals/  pending-approval queue and CLI inbox
sandbox/scoring/    scores runs against AmmoniaSim's answer key
scenarios/          AmmoniaSim scenario YAML plus sandbox ground truth
```

**Hard rules.**
- Truth and observation stay apart. Ground truth is the AmmoniaSim answer key (`runs/<name>/key/`) and simulator
  internals. Only `sandbox/scoring/` may read `key/`. No other package reads it, and nothing outside `sandbox/mcp/`
  imports `ammsim`. `tests/test_boundary.py` enforces both.
- Agents call tools in `sandbox/mcp/` only. They see tags, events, records and documents, nothing else.
- The data model is the contract. Every record joins on `asset_id`. The asset hierarchy follows ISO 14224: site →
  plant → system → equipment unit → subunit → maintainable item. Change a schema only with an ADR and updated
  fixtures, in the same commit.
- Tools that change how equipment runs (setpoints, modes, work orders that stop equipment) create a pending approval
  and never act directly. Parts orders under a configured $ limit are the only automatic writes.
- Runs are reproducible: seeded scenarios, and every LLM call recorded so a run can be replayed exactly.
  Tests use recorded calls and never need network access.

**How each session works.**
- One unchecked item from docs/PLAN.md per session, unless told otherwise. State the plan and its checks first.
- Work on a branch, keep the fast suite green, open a PR. Tick the item with the commit hash only when its tests pass.
- Update ARCHITECTURE.md (and its Mermaid diagram) and add an ADR in the same PR when an interface changes.
- If the task needs a decision the docs don't settle, stop and ask instead of choosing silently.


**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

