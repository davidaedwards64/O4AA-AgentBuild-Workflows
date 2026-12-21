# O4AA-AgentBuild-Workflows

An Okta Workflows export that demonstrates the Okta for AI Agents (O4AA) APIs by building AI Agent objects from an input table (fed from a CSV).

- **Export file:** [`o4AaBuildAgents.folder`](o4AaBuildAgents.folder), a Workflows folder export (`flopack` v1.6.0, created 2026-12-21)
- **Folder name in Workflows:** `O4AA Build Agents`: "A set of flows to build AI Agent objects based on a CSV feed."
- **Connection used:** one `Okta (global)` connection reference. No credentials are included in the export; re-authorise the connection after importing.

> **Import note:** `UT00 - Env Vars` holds environment values (including the Okta org ID) used by the flows. Edit it for your tenant after importing.

## Overview of the pipeline

The build runs as a series of manually triggered `BUILDSTEP` flows. Tables carry state between the steps.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 520, "nodeSpacing": 60, "rankSpacing": 40, "htmlLabels": true}}}%%
flowchart TD
    subgraph R0[" "]
        direction LR
        CSV(["CSV feed"]):::input
    end
    subgraph R1[" "]
        direction LR
        T1[("NewAgents&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;")]:::table
        N1["Input table, loaded from the CSV<br/>agentName, agentDescription, agentOwners,<br/>userAccessApp, resources"]:::note
        T1 --- N1
    end
    subgraph R2[" "]
        direction LR
        B1["BUILDSTEP1<br/>Read List and Create Agents"]:::step
        N2["Clears PostStep1Agents, loops NewAgents<br/>NEWAGENT1 per agent: SUB01 create profile,<br/>SUB02 set owners, UT01 build agent ORN"]:::note
        B1 --- N2
    end
    subgraph R3[" "]
        direction LR
        T2[("PostStep1Agents")]:::table
        N3["First output table, one row per agent<br/>agentName, agentWLPId, clientId, agentOrn,<br/>credType, pubKey, clientSecret"]:::note
        T2 --- N3
    end
    subgraph R4[" "]
        direction LR
        M["MANUAL<br/>Set credentials"]:::manual
        N4["Set credType and pubKey on each<br/>PostStep1Agents row"]:::note
        M --- N4
    end
    subgraph R5[" "]
        direction LR
        B2["BUILDSTEP2<br/>Client Registration for Agents"]:::step
        N5["NEWAGENT2 per agent: SUB03b set public key,<br/>SUB03a get client secret, written back to the row<br/>UT03 / UT03a replicate the rows to PostStep2Agents"]:::note
        B2 --- N5
    end
    subgraph R6[" "]
        direction LR
        T3[("PostStep2Agents")]:::table
        N6["Second output table, created by BUILDSTEP2<br/>agentName, agentWLPId, clientId, agentOrn, resources"]:::note
        T3 --- N6
    end
    subgraph R7[" "]
        direction LR
        B3["BUILDSTEP3<br/>Activate Agents and Assign Users"]:::step
        N7["NEWAGENT3 per agent: SUB04 activate agent,<br/>SUB04a set OIDC app assignments"]:::note
        B3 --- N7
    end
    subgraph R8[" "]
        direction LR
        B4["BUILDSTEP4<br/>Connect machine apps"]:::skipped
        N8["Skipped in this iteration"]:::note
        B4 --- N8
    end
    subgraph R9[" "]
        direction LR
        B5["BUILDSTEP5<br/>Connect Resources for Agents"]:::step
        N9["Reads PostStep2Agents. NEWAGENT5 per agent,<br/>SUB05 dispatcher to SUB05a..g, UT05 splits resources"]:::note
        B5 --- N9
    end

    R0 --> R1
    R1 -->|read| R2
    R2 -->|creates rows| R3
    R3 --> R4
    R4 -->|updated rows| R5
    R5 -->|UT03 copies rows| R6
    R5 --> R7
    R7 -.-> R8
    R8 -.-> R9
    R6 -->|read| R9

    classDef input fill:#ede9fe,stroke:#7c3aed,color:#1f2937
    classDef table fill:#dbeafe,stroke:#2563eb,color:#1f2937
    classDef manual fill:#fef3c7,stroke:#d97706,color:#1f2937
    classDef step fill:#dcfce7,stroke:#16a34a,color:#1f2937
    classDef skipped fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray:5 5,color:#6b7280
    classDef note fill:#ffffff,stroke:#d1d5db,color:#374151,text-align:left
    style R0 fill:none,stroke:none
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
    style R3 fill:none,stroke:none
    style R4 fill:none,stroke:none
    style R5 fill:none,stroke:none
    style R6 fill:none,stroke:none
    style R7 fill:none,stroke:none
    style R8 fill:none,stroke:none
    style R9 fill:none,stroke:none
```

**Legend:** 🟦 table &nbsp; 🟩 BUILDSTEP flow (with the flows it calls) &nbsp; 🟨 manual step &nbsp; 🟪 input &nbsp; ⬜ skipped (dashed)

**Where `PostStep2Agents` comes from:** it is populated by BUILDSTEP2 (via `UT03`, which clears it and copies each `PostStep1Agents` row across using `UT03a`). BUILDSTEP5 then reads it.

**BUILDSTEP4** was intended for connecting machine apps. It is **not part of this iteration** and is not in the export.

## Contents of the export

Parsed from the export: 1 folder, 1 connection reference, 4 tables, 29 flows (307 cards in total).

### Tables
| Table | Purpose | Columns |
|---|---|---|
| `NewAgents` | Definitions for new agents to be created (the CSV input) | `agentName`, `agentDescription`, `agentOwners`, `userAccessApp`, `resources` |
| `PostStep1Agents` | Holding table for newly created agents | `agentName`, `agentWLPId`, `clientId`, `agentOrn`, `credType`, `pubKey`, `clientSecret` |
| `PostStep2Agents` | Used for the machine access apps and resources after client credentials are set | `agentName`, `agentWLPId`, `clientId`, `agentOrn`, `resources` |
| `Secrets` | Secret name to ID lookup | `secretName`, `secretId` |

### Flows
Naming convention: `BUILDSTEPn` (top-level orchestrators) call `NEWAGENTn` (per-agent handlers), which call `SUBnn` (API-level building blocks). `UTnn` are utilities.

| Group | Flows |
|---|---|
| Orchestrators | `BUILDSTEP1`, `BUILDSTEP2`, `BUILDSTEP3`, `BUILDSTEP5` |
| Per-agent handlers | `NEWAGENT1` Register Agent and Assign Owners; `NEWAGENT2` Set Client Credentials; `NEWAGENT3` Activate and Assign Users; `NEWAGENT5` Connect Resources |
| Agent setup | `SUB01` Create Agent Profile; `SUB02` Set Agent Owners; `SUB03a` Get Client Secret; `SUB03b` Set Public Key; `SUB04` Activate Agent; `SUB04a` Set OIDC App Assignments |
| Resource connections | `SUB05` Connect a Resource (dispatcher); `SUB05a` MCP Server OAuth STS; `SUB05b` API Server OAuth STS; `SUB05c` Another AI Agent; `SUB05e` Custom AuthZ Server; `SUB05f` Service Account; `SUB05g` Secret; `SUB05z` Connect Resources |
| Utilities | `UT00` Env Vars; `UT01` Create Agent ORN; `UT02` Build User ORN List; `UT03` Replicate step1 Table to step2 Table; `UT03a` Copy one record across; `UT04` Assign a user to an app; `UT05` Split resource |

### Internal format
The export is a single-line JSON "flopack" with `data.groups`, `data.configs`, `data.tables` and `data.flos`. Each flow uses the newer async format:
- `methods` is the list of cards. Each has a `uuid`, an `address` (e.g. `root:kernel:control:0.0.1:callable`) and a `node.model` holding inputs, outputs and error policy.
- `orderings` maps each card uuid to its successors (the execution graph).
- `display.aliases` maps card ids to connector names (`okta`, `list`).
- `tree` is empty (the flows use the newer Addressing module).

## Status
This README reflects the table/flow structure and call relationships read from the export. The individual API requests inside each `SUB` flow have not yet been documented here.
