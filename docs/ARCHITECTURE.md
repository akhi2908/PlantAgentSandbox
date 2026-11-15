# Architecture

## Layers
```mermaid
flowchart TB
    subgraph SIM["AmmoniaSim (pinned dependency, hidden truth)"]
        SC[scenario.yaml] --> GEN[ammsim generate]
        GEN --> RUN[(run folder)]
        GEN --> KEY[(key/answer_key.json)]
        RUN --> REP[ammsim replay --speed 0]
        REP --> DB[(live.sqlite)]
    end
    subgraph SYS["Simulated enterprise systems"]
        DM[datamodel: asset graph, tag map, records]
        CMMS[(CMMS)]
        INV[(parts inventory)]
        DOCS[(failure-mode documents)]
    end
    subgraph MCP["sandbox/mcp"]
        HT[historian tools]
        AT[asset graph tools]
        CT[CMMS / inventory / docs tools]
        CTRL[control tools: propose only]
    end
    DB --> HT
    DM --> AT
    CMMS --> CT
    INV --> CT
    DOCS --> CT
    HT --> AG[sandbox/agents]
    AT --> AG
    CT --> AG
    AG --> CTRL
    CTRL --> APP[approval queue]
    APP --> UI[inbox and viewer]
    AG --> CASE[(case file)]
    KEY --> SCORE[sandbox/scoring]
    CASE --> SCORE
```

## Where ground truth lives and why
Only in AmmoniaSim's `runs/<name>/key/`. Only `sandbox/scoring/` reads it. Agents reach the plant through
`sandbox/mcp/` (ADR 0002), so what they conclude comes from observations alone.

## Interfaces
To be filled in by milestones 1 (data model), 3 (tool schemas and the simulated clock, ADR 0005) and 6 (approval queue).
