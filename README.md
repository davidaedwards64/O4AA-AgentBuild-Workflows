# O4AA-AgentBuild-Workflows

An Okta Workflows export that demonstrates the Okta for AI Agents (O4AA) APIs by building AI Agent objects from an input table (fed from a CSV).

> **Important:** this is sample code and is not officially supported by Okta. It is shared to help customers build their own import mechanisms, and it may contain errors. Review and test it in a non-production tenant before relying on it.

- **Export file:** [`o4AaBuildAgents.folder`](o4AaBuildAgents.folder), a Workflows folder export (`flopack` v1.6.0, created 2026-12-21)
- **Folder name in Workflows:** `O4AA Build Agents`: "A set of flows to build AI Agent objects based on a CSV feed."
- **Connection used:** one `Okta (global)` connection reference. No credentials are included in the export; re-authorise the connection after importing.

> **Import note:** `UT00 - Env Vars` holds environment values (including the Okta org ID) used by the flows. Edit it for your tenant after importing.

## Table of Contents

- [1. Overview of the pipeline](#1-overview-of-the-pipeline)
- [2. Flow Steps in Detail](#2-flow-steps-in-detail)
  - [2.1 Setup Before Running the Steps](#21-setup-before-running-the-steps)
  - [2.2 BUILDSTEP1 - Read List and Create Agents](#22-buildstep1---read-list-and-create-agents)
  - [2.3 Setup for Client Credentials](#23-setup-for-client-credentials)
  - [2.4 BUILDSTEP2 - Client Registration for Agents](#24-buildstep2---client-registration-for-agents)
  - [2.5 BUILDSTEP3 - Activate Agents and Assign Users](#25-buildstep3---activate-agents-and-assign-users)
  - [2.6 BUILDSTEP5 - Connect Resources for Agents](#26-buildstep5---connect-resources-for-agents)
- [3. Contents of the export](#3-contents-of-the-export)
  - [3.1 Tables](#31-tables)
  - [3.2 Flows](#32-flows)
  - [3.3 Internal format](#33-internal-format)
- [4. Status](#4-status)

## 1. Overview of the pipeline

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
    B3 --> B5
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

**BUILDSTEP4** was intended for connecting machine apps. It is **not part of this iteration** and is not in the export.

## 2. Flow Steps in Detail

### 2.1 Setup Before Running the Steps

**Prerequisites.** The export file must be imported into an Okta Workflows folder, and there must be an Okta connector connection that the flows in that folder can use. The flows use the Okta connector for their API calls and for actions such as Read User and Search Groups. The export refers to a connection named `Okta (global)` but contains no credentials, so after importing, connect it (or choose an existing Okta connection) for the folder's flows. That connection must be authorized to call the Okta APIs used in the steps below.

Three more things must be in place before BUILDSTEP1 is run: the two environment variables in `UT00`, the rows in the `NewAgents` table, and, if any secrets are to be connected to AI agents, the `Secrets` table. The `Secrets` table is described in its own subsection below.

#### Environment variables in `UT00 - Env Vars`

`UT00` is a helper flow that returns two values to the flows that call it. Edit the two **Assign** values in it for your tenant. Both are plain strings.

| Variable | Set it to | Used for |
|---|---|---|
| `oktaOrgId` | Your Okta org ID (starts `00o`) | Building ORNs: user and group owners, custom authorization server, secrets, service accounts, client-auth-settings and the agent ORN |
| `partitionForOrn` | The ORN partition of your org, e.g. `okta` | The partition segment of those same ORNs (`orn:<partitionForOrn>:...`) |

The exported file contains the original author's org ID. Replace it after importing.

> **Check:** `UT01 - Create Agent ORN` hard-codes `okta` in the agent ORN (`orn:okta:directory:<orgId>:workload-principals:ai-agents:<id>`) and does not read `partitionForOrn`. If your org uses a different partition, edit `UT01` as well.

#### The `NewAgents` table

One row per agent to create. All five columns are strings. `userAccessApp` and `resources` may be left blank. `agentName` and `agentOwners` must be filled (owners are required by `SUB02`). `agentDescription` is not validated by the flows.

| Column | Contents |
|---|---|
| `agentName` | The agent's name (`profile.name`). Keep it unique: later steps find the agent again by searching on this name, and `AGT:` connections look agents up by it. |
| `agentDescription` | The agent's description (`profile.description`). |
| `agentOwners` | The owners of the agent. See below. |
| `userAccessApp` | Optional. See below. |
| `resources` | Optional. The resources to connect the agent to (used by BUILDSTEP5). If blank, BUILDSTEP5 makes no connections for that agent. See below. |

> **Note:** the flows assume that every owner and resource named in a row **already exists**. They only look these up. They do not create users, groups, MCP servers, API servers, other agents, authorization servers, service accounts or secrets.

**Example:** two rows in the `NewAgents` table.

![Example NewAgents table](NewAgents-table-example.png)

**`agentOwners`** is a comma-separated list of principals, each prefixed with its type. `SUB02 - Set Agent Owners` applies these rules:

- Prefix users with `USR:` followed by the user's Okta login or user ID (the example uses an email address), and a group with `GRP:` followed by the group's name. For example `USR:alice@example.com,USR:bob@example.com` or `GRP:My-Owners-Group`.
- Do **not** put quotes around the entries (unlike `resources`, where every item is quoted).
- Use **either** users **or** a group. Mixing them fails with "Both users and groups specified"; supplying neither fails with "Neither users or group specified".
- At most **5 users** ("More than 5 users specified").
- At most **one group** ("More than one group").
- Users are looked up with a **Read User** card (`UT02`), and the user's ID is used to build the owner ORN (`orn:<partition>:directory:<orgId>:users:<id>`). The group is found with **Search Groups** (first 200 matching records) and matched exactly on `Profile.Name`, then its ID is used in the ORN (`...:groups:<id>`). The owners are then set with `POST /governance/api/v1/resource-owners`.

**`userAccessApp`** controls which OIDC app the agent signs on with. `SUB01 - Create Agent Profile` checks whether the column is empty:

| Value | Result |
|---|---|
| Blank | The agent is created with `signOnProvider.type = NEW_OIDC_APP`, so Okta creates a new OIDC app for it. |
| An app instance ID | The agent is created with `signOnProvider.type = EXISTING_APP` and `appInstanceId` set to that value, so the new agent is attached to that app. The ID must be of an existing app. |

**`resources`** is a comma-separated list of `TYPE:name` items. `NEWAGENT5` splits the list on commas, and `SUB05 - Connect a Resource` calls `UT05 - Split resource`, which removes the **first and last character** of each item and then splits the rest on `:` into the type code and the name. **Each item must therefore be wrapped in double quotes**, as in the example above: `"MCP:My MCP Server"`. This is different from `agentOwners`, whose entries are **not** quoted. Without the quotes, the first and last letters of the item are cut off. Because `,` and `:` are the delimiters, avoid them inside names.

| Code | Name to give | What happens | Flow |
|---|---|---|---|
| `MCP` | Display name of an MCP server | Finds the server (`metadata.displayName`) and creates an `MCP_SERVER` connection using STS with an access token | `SUB05a` |
| `RES` | Display name of an API server | Same, for an `API_SERVER` | `SUB05b` |
| `AGT` | Name of another AI agent | Finds the agent by `profile.name`, then its A2A server, and creates an `A2A_SERVER` connection with `IDENTITY_ASSERTION` and `ALL_SCOPES`. The target agent must already have an A2A server. | `SUB05c` |
| `CAS` | Name of a custom authorization server | Searches `/api/v1/authorizationServers?q=<name>` and creates an `IDENTITY_ASSERTION` connection with `ALL_SCOPES` | `SUB05e` |
| `SVC` | Name of an OPA service account | Searches `/privileged-access/api/v1/service-accounts` with `match=<name>`, builds the account's ORN from the result, and creates a `SERVICE_ACCOUNT` connection using STS | `SUB05f` |
| `SEC` | Name of an OPA secret | Looks the name up in the `Secrets` table and creates a `VAULT_SECRET` connection using STS | `SUB05g` |
| `AGW` | (agent gateway) | **Not implemented.** The branch is an empty placeholder and creates no connection. | none |

Any other code fails with "Unknown resource type". Each lookup must match **exactly one** object ("Could not uniquely identify ...").

For example: `"MCP:Salesforce MCP","CAS:Orders AS","SEC:db-password"`.


#### The `Secrets` table

The **`Secrets`** table is built manually. It holds one row for each secret that may be connected to an AI agent, with the secret's name (`secretName`) and its ID (`secretId`). An `SEC:<name>` entry in `resources` is matched against `secretName`, and the matching `secretId` is used to build the secret's ORN. The name must match exactly one row.

| Column | Contents |
|---|---|
| `secretName` | The name used after `SEC:` in the `resources` column |
| `secretId` | The ID of the secret, used to build its ORN |

If no secrets are to be connected, this table does not need to be filled in.

### 2.2 BUILDSTEP1 - Read List and Create Agents

BUILDSTEP1 is the first flow to run. It clears `PostStep1Agents`, calls `UT00` for the org ID and partition, reads every row of `NewAgents`, and runs `NEWAGENT1` for each row, one at a time. For each agent, `NEWAGENT1` picks the `agentName`, `agentDescription`, `agentOwners` and `userAccessApp` values from the row, then calls `SUB01` to create the agent, `UT01` to build the agent's ORN, and `SUB02` to set its owners. It then writes a row to `PostStep1Agents` with `agentName`, `agentWLPId`, `clientId` and `agentOrn`. The `credType`, `pubKey` and `clientSecret` columns are left empty for the later steps.

At the completion of BUILDSTEP1 you will have new AI Agents created in a STAGED status with Owners assigned.

![AI agents in STAGED status with owners assigned, after BUILDSTEP1](After-BuildStep1.png)

#### SUB01 - Create Agent Profile

Creates the agent and reads it back to get its IDs. `NEWAGENT1` passes in `agentName`, `agentDesc` and `userAccessApp`; the flow returns `agentId` and `linkedAppId`.

**1. Create the agent.** If `userAccessApp` is empty, the flow builds a `NEW_OIDC_APP` sign-on provider; otherwise it builds an `EXISTING_APP` one with that value as `appInstanceId` (see the `userAccessApp` table in the `NewAgents` table subsection of 2.1).

`POST /workload-principals/api/v2/ai-agents`

```json
{
  "profile": {
    "name": "<agentName>",
    "description": "<agentDescription>"
  },
  "signOnProvider": {
    "type": "NEW_OIDC_APP"
  }
}
```

For an existing app, `signOnProvider` is instead:

```json
{ "type": "EXISTING_APP", "appInstanceId": "<userAccessApp>" }
```

The flow stops with "Agent creation failed" (500) unless the response status is `201`.

**2. Read the agent back.** The flow waits 10 seconds, then searches for the agent by name and takes the first result.

`GET /workload-principals/api/v2/ai-agents`

| Query parameter | Value |
|---|---|
| `search` | `profile.name eq "<agentName>"` |

From that result it picks `id`, `oauthClient.clientId` and `signOnProvider.appInstanceId`, and returns `agentId` and `linkedAppId` to `NEWAGENT1`. The export doesn't show which of the picked values feeds `linkedAppId`. Because the search is by name and only the first result is used, a duplicate `agentName` could return the wrong agent.

#### SUB02 - Set Agent Owners

Checks the `agentOwners` text, converts it to ORNs, and sets the owners on the new agent. `NEWAGENT1` passes in `agentOrn`, `agentOwners`, `oktaOrgId` and `partitionForOrn`. The format and rules for `agentOwners` are in the `NewAgents` table subsection of 2.1.

**1. Validate and look up the principals.** The flow looks for the `USR:` and `GRP:` prefixes and fails if both or neither are present. It then follows one of two paths. These steps use Okta connector cards, not direct API calls.

| Owners | What the flow does |
|---|---|
| Users | Splits the list on commas and fails if there are more than 5. `UT02` is run for each user: it takes the text after `USR:`, reads the user with a **Read User** card (accepts a user ID or a login), and builds `orn:<partition>:directory:<orgId>:users:<userId>`. |
| Group | Fails if more than one group is given. Removes `GRP:`, finds the group with a **Search Groups** card (first 200 matches on `profile.name`) and an exact match on `Profile.Name`, and builds `orn:<partition>:directory:<orgId>:groups:<groupId>`. |

**2. Set the owners.** The flow posts the principal ORNs and the agent's ORN to the governance API.

`POST /governance/api/v1/resource-owners`

```json
{
  "principalOrns": [
    "orn:<partition>:directory:<orgId>:users:<userId>"
  ],
  "resourceOrns": [
    "<agentOrn>"
  ]
}
```

`principalOrns` holds the user ORNs, or the single group ORN. `resourceOrns` holds the new agent's ORN, which `UT01` built as `orn:okta:directory:<orgId>:workload-principals:ai-agents:<agentId>`. The flow doesn't check the response status of this call, so a failure here won't stop the run.

Example body, with two user owners:

```json
{
  "principalOrns": [
    "orn:okta:directory:00or4k1xtvlY3uTN31d7:users:00uttth3gaGpYcHfS1d7",
    "orn:okta:directory:00or4k1xtvlY3uTN31d7:users:00ur4kbpj2e2dHQbG1d7"
  ],
  "resourceOrns": [
    "orn:okta:directory:00or4k1xtvlY3uTN31d7:workload-principals:ai-agents:wlp17i6drfqClgMKB1d8"
  ]
}
```

Note that this API is a Governance API from Okta Identity Governance, not a standard O4AA API.

### 2.3 Setup for Client Credentials

This is the manual step between BUILDSTEP1 and BUILDSTEP2 in the diagram. After BUILDSTEP1 has run, the first output table, `PostStep1Agents`, holds one row per new agent. It is where you specify the client credentials for each agent.

It is kept separate from `NewAgents` because it is disposable. `NewAgents` is the permanent definition of the agents you want, whereas `PostStep1Agents` is cleared at the start of every BUILDSTEP1 run and rebuilt from `NewAgents`. Re-running BUILDSTEP1 therefore discards anything you entered here, including a generated `clientSecret`.

| Column | Filled by | Contents |
|---|---|---|
| `agentName` | BUILDSTEP1 | The agent's name, copied from `NewAgents` |
| `agentWLPId` | BUILDSTEP1 | The agent's ID (`wlp...`) |
| `clientId` | BUILDSTEP1 | The client ID of the OIDC app the agent is linked to (`0oa...`) |
| `agentOrn` | BUILDSTEP1 | The agent's ORN |
| `credType` | **You** | How the agent will authenticate. See below. |
| `pubKey` | **You** | The public key, when `credType` is `PUBKEY`. Leave blank otherwise. |
| `clientSecret` | BUILDSTEP2 | The generated client secret, when `credType` is `SECRET` |

#### `credType` values

`NEWAGENT2` reads `credType` for each row and acts on the following values. Use the upper-case spelling shown.

| Value | What BUILDSTEP2 does |
|---|---|
| `SECRET` | The workflows generate a client secret for the agent to use, and write it back to the `clientSecret` column. |
| `PUBKEY` | The public key in `pubKey` is applied to the agent. The key was generated outside the workflows, from a private key that you keep. |
| `IGNORE` | The row is skipped and no credentials are set for that agent. |

Any other value (including a blank) fails with "Invalid cred type specified".

#### `pubKey` format

> **Note:** Workflows does not have a mechanism to generate and save private/public key pairs, so this section assumes this is done externally and the public key is passed into the flows via the table.

`pubKey` holds a public key in JSON Web Key (JWK) format, pasted into the cell as text. For example:

```json
{
  "kty": "RSA",
  "alg": "RS256",
  "use": "sig",
  "kid": "key-1",
  "e": "AQAB",
  "n": "xZypZi00O7IC_9XnSxIfmDrps_uLYXziyDnJUk6NFdVQgkQt3e6yisFlkw0VFn0JbHkOCMgIAFMbEND6hXDo1Jy3YeViXzr9SABP3CbJWNgvWX4TIFwjKCpa_VEjobGahGU-nDTpZgkxaDdTH2krHG-SO7SUabiN3Lg0Z46iw23vim9cSNwX7Z6BqGxDzbmajdcdRBglclR-nhaWhzIhXIPv4Jdyc4SZOpV9HFGScLfcGpr0EHZltDfG7OF3JPgoyJ9_AjBIMdnkrXKW5JuVc8kDWEBfZXzHXx-BrcIjyOssTkptxCezAQSYxe_FJ3xqR_Xfyn4xDYKT19J3HUtfVw"
}
```

This is a public key, so it is safe to share. It contains only the public fields (`kty`, `alg`, `use`, `kid`, `e`, `n`). Never paste the private key, which would also contain fields such as `d`, `p` and `q`.

**Example:** `PostStep1Agents` after BUILDSTEP1, with `credType` (and `pubKey`, for the second agent) entered and BUILDSTEP2 not yet run.

![Example PostStep1Agents table](PostStep1Agents-table-example.png)

### 2.4 BUILDSTEP2 - Client Registration for Agents

BUILDSTEP2 reads every row of `PostStep1Agents` and runs `NEWAGENT2` for each row, one at a time. `NEWAGENT2` reads the row's `credType` and calls `SUB03a` for `SECRET` or `SUB03b` for `PUBKEY`. A row set to `IGNORE` is skipped, and any other value stops with "Invalid cred type specified". When all rows have been processed, BUILDSTEP2 calls `UT03`, which clears `PostStep2Agents` and then copies each `PostStep1Agents` row into it with `UT03a`. `UT03a` finds the agent's `NewAgents` row by `agentName` and adds its `resources` value, so the new table carries `agentName`, `agentWLPId`, `clientId`, `agentOrn` and `resources` for BUILDSTEP5.

At the completion of BUILDSTEP2 each agent has its client credential set up and active, shown on the agent's **Client registration** page. The agents are still in STAGED status.

**Example:** an agent with `credType` set to `SECRET`, which now has an active client secret.

![Agent with an active client secret after BUILDSTEP2](After-BuildStep2-Secret.png)

**Example:** an agent with `credType` set to `PUBKEY`, which now has an active public/private key.

![Agent with an active public key after BUILDSTEP2](After-BuildStep2-PubKey.png)

#### SUB03a - Get Client Secret

Generates a client secret for the agent, switches the agent's linked OIDC app to use it, and saves the secret in the table row. `NEWAGENT2` passes in the `PostStep1Agents` row.

**1. Generate the secret.** No request body is sent.

`POST /workload-principals/api/v2/ai-agents/{agentWLPId}/credentials/secrets`

The flow stops with "Failed to generate secret" (500) unless the status is `201`. From the response it picks `id`, `status` and `client_secret`.

**2. Read the linked app.** The app is the one in the row's `clientId` column.

`GET /oauth2/v1/clients/{clientId}`

The flow stops with "Could not retrieve app" unless the status is `200`. It picks `client_id`, `client_name`, `client_uri`, `logo_uri`, `redirect_uris`, `post_logout_redirect_uris`, `response_types`, `grant_types` and `application_type`.

**3. Change the app to use the client secret.** The flow sends back the same app settings with the token endpoint authentication method changed. The export builds only one path for these two calls, so this `PUT` goes to the same URL as the `GET`.

`PUT /oauth2/v1/clients/{clientId}`

```json
{
  "client_id": "<client_id>",
  "client_name": "<client_name>",
  "client_uri": "<client_uri>",
  "logo_uri": "<logo_uri>",
  "redirect_uris": ["<redirect_uris>"],
  "post_logout_redirect_uris": ["<post_logout_redirect_uris>"],
  "response_types": ["<response_types>"],
  "grant_types": ["<grant_types>"],
  "token_endpoint_auth_method": "client_secret_basic",
  "application_type": "<application_type>"
}
```

The flow stops with "Error changing app to client secret" unless the status is `200`.

**4. Save the secret.** The flow writes `client_secret` to the `clientSecret` column of the agent's row in `PostStep1Agents`. The secret is stored there in plain text, which is another reason to treat the table as disposable.

The `/oauth2/v1/clients` calls are the standard Okta OAuth client API, not an O4AA API.

#### SUB03b - Set Public Key

Adds the agent's public key and activates it. `NEWAGENT2` passes in the `PostStep1Agents` row, and the key is the JWK in its `pubKey` column.

**1. Add the key.**

`POST /workload-principals/api/v2/ai-agents/{agentWLPId}/credentials/jwks`

The request body is the public key from `pubKey` (see 2.3). The flow stops with "Failed to apply public key" (500) unless the status is `201`. From the response it picks `id` (the new key's ID) and `status`.

**2. Read the new key back.**

`GET /workload-principals/api/v2/ai-agents/{agentWLPId}/credentials/jwks/{keyId}`

**3. Activate the key.** No request body is sent.

`POST <key URL>/lifecycle/activate`

The URL for this call is built from a value in the previous response, followed by `/lifecycle/activate`. The export doesn't show which field is used, but it is presumably the key's own URL, which would make the call `POST /workload-principals/api/v2/ai-agents/{agentWLPId}/credentials/jwks/{keyId}/lifecycle/activate`. The flow stops with "Failed to activate key" (500) unless the status is `200`.

### 2.5 BUILDSTEP3 - Activate Agents and Assign Users

BUILDSTEP3 reads every row of `PostStep1Agents` and runs `NEWAGENT3` for each, one at a time. `NEWAGENT3` takes the row's `agentWLPId`, `agentName` and `clientId`, then calls `SUB04` to activate the agent, followed by `SUB04a` to assign users to the agent's linked OIDC app (the app in the `clientId` column).

The order matters: users cannot be assigned to the linked app unless the agent is `ACTIVE`, so the agent is activated first.

As a design choice for this sample set of workflows, the users assigned to the linked app are the agent's **owners** (the `agentOwners` value from `NewAgents`). After that, managing the users assigned to these apps is up to you; the workflows do not maintain them.

At the completion of BUILDSTEP3 each agent is ACTIVE and its owners are assigned to its linked app.

**Agent1** (owner is a group): the agent is ACTIVE, and the User access page shows the assignments.

![DAE WF Agent1 after BUILDSTEP3: ACTIVE with users and groups assigned](After-BuildStep3-Agent1.png)

The linked app's Assignments tab for Agent1:

![Assignments on the DAE WF Agent1 linked app](After-BuildStep3-App1.png)

**Agent2** (owners are two users): the agent is ACTIVE with 2 individual users assigned.

![DAE WF Agent2 after BUILDSTEP3: ACTIVE with 2 individual users assigned](After-BuildStep3-Agent2.png)

The linked app's Assignments tab for Agent2:

![Assignments on the DAE WF Agent2 linked app](After-BuildStep3-App2.png)

#### SUB04 - Activate Agent

Activates the agent. `NEWAGENT3` passes in the agent's ID (`agentWLPId`).

`POST /workload-principals/api/v1/ai-agents/{agentWLPId}/lifecycle/activate`

No request body or query is sent. The flow stops with "Agent activation failed" (500) unless the status is `202`. A `202` means the request was accepted; the flow does not poll for the activation to finish. Note that this call uses the **v1** path, unlike the v2 paths used in the earlier steps.

#### SUB04a - Set OIDC App Assignments

Assigns the agent's owners to its linked app. `NEWAGENT3` passes in `appId` (the `clientId` column) and `agentName`. This flow makes no direct HTTP calls. It uses Okta connector actions to read users and groups and to assign them to the app.

**1. Read the owners.** The flow finds the agent's row in `NewAgents` by `agentName` and reads its `agentOwners` value. The owners therefore come from `NewAgents`, not from `PostStep1Agents`.

**2. Validate.** The same rules apply as in `SUB02` (see the `NewAgents` table subsection of 2.1): users or a group but not both, at most 5 users, and at most one group.

**3. Assign.** The flow follows one of two paths.

| Owners | What the flow does |
|---|---|
| Users | `UT04` is run for each user. It takes the text after `USR:`, reads the user with a **Read User** card (login or user ID), and assigns that user to the app with an **Assign User to Application for SSO** card. |
| Group | Removes `GRP:`, finds the group with a **Search Groups** card set to "First Matching Record", and assigns it to the app with an **Assign Group to Application** card. |

Unlike `SUB02`, the group lookup here has no exact-name check on the result. If more than one group's name matches the search text, the first match is the one assigned.

### 2.6 BUILDSTEP5 - Connect Resources for Agents

BUILDSTEP5 calls `UT00` for the org ID and partition, then reads every row of `PostStep2Agents` and runs `NEWAGENT5` for each, one at a time. `PostStep2Agents` is a temporary table that merges data from the original `NewAgents` table (the `resources`) and `PostStep1Agents` (the agent ID, ORN and client ID). BUILDSTEP2 builds it so that the original table is never altered.

For each agent, `NEWAGENT5` skips the row if `resources` is blank. Otherwise it splits the list on commas and runs `SUB05` for each item. `SUB05` uses `UT05` to split the item into a type code and a name, and runs the matching flow for that type. That flow looks up the resource, builds the connection request body, and passes it to `SUB05z`, which creates the connection. As noted in the `NewAgents` table subsection of 2.1, the resources must already exist.

The type codes and their flows are listed in the `NewAgents` table subsection of 2.1. In summary:

| Code | Resource | Flow |
|---|---|---|
| `MCP` | MCP server | `SUB05a` |
| `RES` | API server (application) | `SUB05b` |
| `AGT` | Another AI agent (A2A) | `SUB05c` |
| `CAS` | Custom authorization server | `SUB05e` |
| `SVC` | OPA service account | `SUB05f` |
| `SEC` | OPA secret | `SUB05g` |

At the completion of BUILDSTEP5 each agent has its resource connections, shown on the agent's **Resource connections** page.

**Agent1:** two MCP server connections and a secret.

![DAE WF Agent1 resource connections: two MCP servers and a secret](After-BuildStep5-Agent1.png)

**Agent2:** a service account, a custom authorization server, an application (an API server) and an AI agent (an A2A connection).

![DAE WF Agent2 resource connections: service account, authorization server, application and AI agent](After-BuildStep5-Agent2.png)

#### SUB05 - Connect a Resource

The dispatcher. `NEWAGENT5` passes in the agent's row (`agentObj`), the current resource item (`currentRes`), `orgId` and `partitionForOrn`.

`UT05` removes the first and last character of the item (the double quotes) and splits the rest on `:` into `resourceType` and `resourceName`. `SUB05` then compares `resourceType` with the codes in the table above and calls the matching flow, passing in the agent row and the resource name (and the org ID and partition where that flow needs them).

- `AGW` (agent gateway) is an empty placeholder that creates no connection.
- Any other code fails with "Unknown resource type" (500).
- There is no `SUB05d` in the export.

#### SUB05a - Connect MCP Server OAuth STS

Connects the agent to an MCP server using brokered access (STS) with an access token. The name is the MCP server's display name.

**1. Find the MCP server.**

`GET /resource-servers/api/v2/mcp-servers`

| Query parameter | Value |
|---|---|
| `search` | `metadata.displayName eq "<name>"` |

The flow stops with "Failed to find MCP Server" unless the status is `200`, and with "Could not uniquely identify MCP Server" unless exactly one server is returned. It keeps the server's `orn`.

**2. Find its client auth settings.** The flow does not check the status of this call.

`GET /resource-servers/api/v2/client-auth-settings`

| Query parameter | Value |
|---|---|
| `search` | `resourceOrn eq "<MCP server orn>"` |

It takes the first result's `id` and builds `<authSettingsOrn>` as `orn:<partitionForOrn>:idp:<oktaOrgId>:client-auth-settings:<id>`.

**3. Connection body** (sent by `SUB05z`):

```json
{
  "actor": { "wlpId": "<agentWLPId>" },
  "protocol": {
    "protocolType": "STS",
    "credential": {
      "credentialType": "ACCESS_TOKEN",
      "orn": "<authSettingsOrn>"
    }
  },
  "resource": {
    "resourceType": "MCP_SERVER",
    "orn": "<MCP server orn>"
  },
  "resourceIdentifier": "<authSettingsOrn>"
}
```

#### SUB05b - Connect API Server OAuth STS

The same as `SUB05a`, but for an API server (shown in the console as an application). The name is the API server's display name.

**1.** `GET /resource-servers/api/v2/api-servers` with `search` = `metadata.displayName eq "<name>"`. The flow stops with "Failed to find API Server" unless the status is `200`, and with "Could not uniquely identify API Server" unless exactly one is returned.

**2.** The client auth settings lookup is identical to `SUB05a` (`GET /resource-servers/api/v2/client-auth-settings` with `search` = `resourceOrn eq "<API server orn>"`).

**3. Connection body:**

```json
{
  "actor": { "wlpId": "<agentWLPId>" },
  "protocol": {
    "protocolType": "STS",
    "credential": {
      "credentialType": "ACCESS_TOKEN",
      "orn": "<authSettingsOrn>"
    }
  },
  "resource": {
    "resourceType": "API_SERVER",
    "orn": "<API server orn>"
  },
  "resourceIdentifier": "<authSettingsOrn>"
}
```

#### SUB05c - Connect Another AI Agent

Connects the agent to another AI agent through that agent's A2A server, using identity assertion. The name is the other agent's `profile.name`. The other agent must already have an A2A server.

> **Warning:** this section only results in the A2A link showing from the new agent to the existing AI agent. It does not show the Machine App connection from the new agent to the AI agent in the UI. This has not been resolved.

**1. Find the agent.**

`GET /workload-principals/api/v2/ai-agents`

| Query parameter | Value |
|---|---|
| `search` | `profile.name eq "<name>"` |

The flow stops unless the status is `200` and exactly one agent is returned. (Both error messages say "API Server"; the text was copied from `SUB05b`.) It keeps the agent's `id`.

**2. Read its A2A server.** The A2A server uses the same ID as the agent.

`GET /resource-servers/api/v2/a2a-servers/{id}`

The flow stops with "A2A object for Agent not found" unless the status is `200`. It keeps the server's `orn`.

**3. Find its authorization server.** The flow does not check the status of this call.

`GET /resource-servers/api/v2/a2a-servers/{id}/authorization-servers`

It takes the first result and keeps its `authorizationServer.orn`.

**4. Connection body:**

```json
{
  "actor": { "wlpId": "<agentWLPId>" },
  "protocol": {
    "protocolType": "IDENTITY_ASSERTION",
    "scopeCondition": "ALL_SCOPES",
    "scopes": ["*"]
  },
  "resource": {
    "resourceType": "A2A_SERVER",
    "orn": "<A2A server orn>"
  },
  "authorizationServer": { "orn": "<authorizationServer orn>" }
}
```

#### SUB05e - Connect Custom AuthZ Server

Connects the agent to a custom authorization server, using identity assertion with all scopes. The name is used as a search on the authorization server's name.

**1. Find the authorization server.** This is the standard Okta API, not an O4AA API.

`GET /api/v1/authorizationServers?q=<name>`

The flow stops with "Failed to find Custom AS" unless the status is `200`, and with "Could not uniquely identify Custom AS" unless exactly one is returned. Because `q` is a search, a name that also matches other servers will fail the uniqueness check. The flow builds `<authorizationServerOrn>` as `orn:<partitionForOrn>:idp:<oktaOrgId>:authorization_servers:<id>`.

**2. Connection body.** There is no `resource` object, only the authorization server:

```json
{
  "actor": { "wlpId": "<agentWLPId>" },
  "protocol": {
    "protocolType": "IDENTITY_ASSERTION",
    "scopeCondition": "ALL_SCOPES",
    "scopes": ["*"]
  },
  "authorizationServer": { "orn": "<authorizationServerOrn>" }
}
```

#### SUB05f - Connect Service Account

Connects the agent to an OPA-vaulted service account using STS. The name is searched for in Okta Privileged Access.

**1. Find the service account.** This is an Okta Privileged Access API, not an O4AA API.

`GET /privileged-access/api/v1/service-accounts`

| Query parameter | Value |
|---|---|
| `match` | `<name>` |

The flow stops with "Failed to find Service Account" unless the status is `200`, and with "Could not uniquely identify Service Account" unless exactly one is returned. From the result it builds the account's ORN as `<containerOrn>:service_accounts:<id>`, then changes the first `:idp:` to `:pam:`.

**2. Connection body:**

```json
{
  "actor": { "wlpId": "<agentWLPId>" },
  "protocol": { "protocolType": "STS" },
  "resource": {
    "resourceType": "SERVICE_ACCOUNT",
    "orn": "<service account orn>"
  }
}
```

#### SUB05g - Connect Secret

Connects the agent to an OPA-vaulted secret using STS. There is no API lookup: the name is matched against `secretName` in the `Secrets` table (see the `Secrets` table subsection of 2.1), and exactly one row must match ("Couldn't find a unique secret"). The flow builds the ORN from that row's `secretId` as `orn:<partitionForOrn>:pam:<oktaOrgId>:secrets:<secretId>`.

**Connection body:**

```json
{
  "actor": { "wlpId": "<agentWLPId>" },
  "protocol": { "protocolType": "STS" },
  "resource": {
    "resourceType": "VAULT_SECRET",
    "orn": "<secret orn>"
  }
}
```

#### SUB05z - Connect Resources

The common step that creates every connection. Each of `SUB05a` to `SUB05g` passes it the body it has built (`bodyObj`), shown above.

`POST /resource-connections/api/v2/connections`

The request body is the object built by the calling flow. The flow stops with an error unless the status is `201`.

## 3. Contents of the export

Parsed from the export: 1 folder, 1 connection reference, 4 tables, 29 flows (307 cards in total).

### 3.1 Tables
| Table | Purpose | Columns |
|---|---|---|
| `NewAgents` | Definitions for new agents to be created (the CSV input) | `agentName`, `agentDescription`, `agentOwners`, `userAccessApp`, `resources` |
| `PostStep1Agents` | Holding table for newly created agents | `agentName`, `agentWLPId`, `clientId`, `agentOrn`, `credType`, `pubKey`, `clientSecret` |
| `PostStep2Agents` | Used for the machine access apps and resources after client credentials are set | `agentName`, `agentWLPId`, `clientId`, `agentOrn`, `resources` |
| `Secrets` | Manually built lookup of the secrets that may be connected to an agent (name to ID) | `secretName`, `secretId` |

### 3.2 Flows
Naming convention: `BUILDSTEPn` (top-level orchestrators) call `NEWAGENTn` (per-agent handlers), which call `SUBnn` (API-level building blocks). `UTnn` are utilities.

| Group | Flows |
|---|---|
| Orchestrators | `BUILDSTEP1`, `BUILDSTEP2`, `BUILDSTEP3`, `BUILDSTEP5` |
| Per-agent handlers | `NEWAGENT1` Register Agent and Assign Owners; `NEWAGENT2` Set Client Credentials; `NEWAGENT3` Activate and Assign Users; `NEWAGENT5` Connect Resources |
| Agent setup | `SUB01` Create Agent Profile; `SUB02` Set Agent Owners; `SUB03a` Get Client Secret; `SUB03b` Set Public Key; `SUB04` Activate Agent; `SUB04a` Set OIDC App Assignments |
| Resource connections | `SUB05` Connect a Resource (dispatcher); `SUB05a` MCP Server OAuth STS; `SUB05b` API Server OAuth STS; `SUB05c` Another AI Agent; `SUB05e` Custom AuthZ Server; `SUB05f` Service Account; `SUB05g` Secret; `SUB05z` Connect Resources |
| Utilities | `UT00` Env Vars; `UT01` Create Agent ORN; `UT02` Build User ORN List; `UT03` Replicate step1 Table to step2 Table; `UT03a` Copy one record across; `UT04` Assign a user to an app; `UT05` Split resource |

### 3.3 Internal format
The export is a single-line JSON "flopack" with `data.groups`, `data.configs`, `data.tables` and `data.flos`. Each flow uses the newer async format:
- `methods` is the list of cards. Each has a `uuid`, an `address` (e.g. `root:kernel:control:0.0.1:callable`) and a `node.model` holding inputs, outputs and error policy.
- `orderings` maps each card uuid to its successors (the execution graph).
- `display.aliases` maps card ids to connector names (`okta`, `list`).
- `tree` is empty (the flows use the newer Addressing module).

## 4. Status

This README documents the steps run in this iteration (BUILDSTEP1, BUILDSTEP2, BUILDSTEP3 and BUILDSTEP5) and the SUB flows they call, including the API calls, query strings and request bodies, as read from the export (created 2026-12-21). The screenshots were taken after running the flows.

**Scope and known limitations**

- **BUILDSTEP4 is not included.** It was intended for connecting machine apps and is skipped in this iteration.
- **Agent connections (`AGT`) are incomplete.** `SUB05c` creates the A2A link from the new agent to the existing AI agent, but the Machine App connection is not shown in the UI. This has not been resolved (see 2.6).
- **Agent gateway (`AGW`) is a placeholder.** It is accepted in `resources` but creates no connection.
- **Credential types:** only `SECRET`, `PUBKEY` and `IGNORE` are supported (see 2.3).
- **Existing objects are assumed.** The flows do not create owners, resources or the `Secrets` table entries (see the `NewAgents` table subsection of 2.1).
- **App assignments are not maintained.** The agent's owners are assigned to its linked app when the agent is activated. Managing those assignments afterwards is up to you (see 2.5).

**Points to check when adapting the flows**

- `UT01` hard-codes the `okta` partition in the agent ORN (see the environment variables subsection of 2.1).
- `SUB02` does not check the status of the owners call (see 2.2).
- `SUB04a` finds a group with "First Matching Record" and no exact-name check (see 2.5).
- Some details are not visible in the export, such as the source of the URL in the `SUB03b` activate call. These are marked where they occur.

**Hard-coded behaviour** (not configurable without editing the flows)

- **Scopes:** `CAS` and `AGT` connections always use `ALL_SCOPES` with `["*"]`. MCP server and API server connections send no scopes.
- **Protocols:** MCP server and API server connections are always STS with an access token. The client secret path always sets the linked app's `token_endpoint_auth_method` to `client_secret_basic`.
- **Waits and limits:** `SUB01` always waits 10 seconds before reading the new agent back. `SUB02` searches at most 200 groups.
- **ORNs:** only the partition comes from `UT00`. The other segments (`idp`, `directory`, `pam`) are fixed in the flows.
- **Flow history:** `UT00`, `UT03` and `UT03a` have flow history logging switched off, so their runs are not recorded in the flow history.

**Running the flows**

- **No filtering or duplicate checks:** BUILDSTEP2, BUILDSTEP3 and BUILDSTEP5 process every row in their tables each time they run. BUILDSTEP1 does not check whether an agent already exists in Okta, so running it again may fail or create duplicates, depending on how Okta handles a repeated name.
- **Timing of the `resources` copy:** `resources` is copied into `PostStep2Agents` when BUILDSTEP2 runs. If you change `resources` in `NewAgents` afterwards, run BUILDSTEP2 again before BUILDSTEP5. The owners used by BUILDSTEP3 are read from `NewAgents` when BUILDSTEP3 runs.
- **Licensing:** setting owners uses a Governance API, so it requires Okta Identity Governance. The `SVC` and `SEC` resource types require Okta Privileged Access.
