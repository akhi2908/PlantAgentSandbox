# PlantAgentSandbox

A working environment where AI agents run plant services (monitor, diagnose, plan, order parts, guide the field
technician, report) on simulated data from [AmmoniaSim](https://github.com/akhi2908/AmmoniaSim). Engineers approve
anything that changes how equipment runs. Simulated data only.

## Setup
```
python3 -m venv .venv
.venv/bin/pip install -e ".[test]"
.venv/bin/pytest
```

## Docs
- docs/PLAN.md: milestones and status
- docs/ARCHITECTURE.md: layers, data flow, where ground truth lives
- docs/decisions/: ADRs
- .claude/CLAUDE.md: rules for Claude Code sessions
