# O4AA-AgentBuild-Workflows

An Okta Workflows export that demonstrates the Okta for AI Agents (O4AA) APIs by building AI Agent objects from an input table (fed from a CSV).

- **Export file:** [`o4AaBuildAgents.folder`](o4AaBuildAgents.folder), a Workflows folder export (`flopack` v1.6.0, created 2026-12-21)
- **Folder name in Workflows:** `O4AA Build Agents`: "A set of flows to build AI Agent objects based on a CSV feed."
- **Connection used:** one `Okta (global)` connection reference. No credentials are included in the export; re-authorise the connection after importing.

> **Import note:** `UT00 - Env Vars` holds environment values (including the Okta org ID) used by the flows. Edit it for your tenant after importing.

## Overview of the pipeline

The build runs as a series of manually triggered `BUILDSTEP` flows. Tables carry state between the steps.

```mermaid
%%{init: {"block": {"padding": 28}}}%%
block-beta
    columns 5
    space:2 CSV(["CSV feed"]) space:2
    space:2 T1[("NewAgents")] N1["Input table, loaded from the CSV<br/>agentName, agentDescription, agentOwners,<br/>userAccessApp, resources"]:2
    space:2 B1["BUILDSTEP1<br/>Read List and Create Agents"] N2["Clears PostStep1Agents, loops NewAgents<br/>NEWAGENT1 per agent: SUB01 create profile,<br/>SUB02 set owners, UT01 build agent ORN"]:2
    space:2 T2[("PostStep1Agents")] N3["First output table, one row per agent<br/>agentName, agentWLPId, clientId, agentOrn,<br/>credType, pubKey, clientSecret"]:2
    space:2 M["MANUAL<br/>Set credentials"] N4["Set credType and pubKey on each<br/>PostStep1Agents row"]:2
    space:2 B2["BUILDSTEP2<br/>Client Registration for Agents"] N5["NEWAGENT2 per agent: SUB03b set public key,<br/>SUB03a get client secret (written back to the row)<br/>UT03 / UT03a replicate rows to PostStep2Agents"]:2
    N7["NEWAGENT3 per agent:<br/>SUB04 activate agent,<br/>SUB04a set OIDC app assignments"] B3["BUILDSTEP3<br/>Activate Agents<br/>and Assign Users"] space T3[("PostStep2Agents")] N6["Second output table,<br/>created by BUILDSTEP2<br/>agentName, agentWLPId,<br/>clientId, agentOrn, resources"]
    N8["Skipped in<br/>this iteration"] B4["BUILDSTEP4<br/>Connect machine apps"] space:3
    space:2 B5["BUILDSTEP5<br/>Connect Resources for Agents"] N9["Reads PostStep2Agents. NEWAGENT5 per agent,<br/>SUB05 dispatcher to SUB05a..g,<br/>UT05 splits the resources string"]:2

    CSV --> T1
    T1 --> B1
    B1 --> T2
    T2 --> M
    M --> B2
    B2 --> B3
    B2 --> T3
    B3 --> B4
    B4 --> B5
    T3 --> B5

    classDef input font-size:22px,fill:#ede9fe,stroke:#7c3aed,color:#1f2937
    classDef table font-size:22px,fill:#dbeafe,stroke:#2563eb,color:#1f2937
    classDef manual font-size:22px,fill:#fef3c7,stroke:#d97706,color:#1f2937
    classDef step font-size:22px,fill:#dcfce7,stroke:#16a34a,color:#1f2937
    classDef skipped font-size:22px,fill:#f3f4f6,stroke:#9ca3af,stroke-dasharray:5 5,color:#6b7280
    classDef note font-size:18px,fill:#ffffff,stroke:#d1d5db,color:#374151
    class CSV input
    class T1,T2,T3 table
    class M manual
    class B1,B2,B3,B5 step
    class B4 skipped
    class N1,N2,N3,N4,N5,N6,N7,N8,N9 note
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
