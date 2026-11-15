# 0001: Separate repository; AmmoniaSim is a pinned dependency

**Context.** AmmoniaSim produces historian data for evaluating agents. The agent sandbox is a different product:
systems, tools, agents, approvals and scoring around that plant.
**Decision.** The sandbox is its own repo. It installs AmmoniaSim from GitHub, pinned to a commit, and uses only its
public interface: the CLI, scenario YAML, the run folder and `Historian`. Nothing is copied or patched.
**Consequences.** Simulator changes the sandbox needs go to AmmoniaSim as upstream requests, then the pin is
bumped. Other plants could later be swapped in behind the same MCP tools.
