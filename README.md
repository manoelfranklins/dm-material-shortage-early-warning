# Material Shortage Early Warning with n8n and SAP Digital Manufacturing

> **Published on SAP Community:** [Material Shortage Early Warning with n8n and SAP Digital Manufacturing](https://community.sap.com/t5/supply-chain-management-blog-posts-by-sap/material-shortage-early-warning-with-n8n-and-sap-digital-manufacturing/ba-p/14544293)

A starved production line is one of the most expensive things on a shop floor. People stand idle, machines sit warm and unused, and the schedule slips — all because a component did not reach the line in time. The good news is that everything needed to prevent it already lives in SAP Digital Manufacturing. It is just spread across different APIs, waiting for someone to connect the dots.

This workflow connects them. Every 15 minutes it checks every released order, works out which components are short, confirms whether the missing material even exists in the plant, and posts a clean summary into a Microsoft Teams chat before the line actually stops.

![Stop Shortages Before the Line](Images/Stop%20Shortages%20Before%20the%20Line.png)

---

## What it does

- Every 15 minutes, look at today's released orders.
- For each order, compare how much of each component is staged against how much it needs.
- For every shortfall, check on-hand stock to decide if it is a "just stage it" situation or a genuine shortage that needs follow-up.
- If anything is short, post one formatted HTML card into a Teams chat. If nothing is short, stay quiet.

That last point matters. **An alert that fires only when there is a problem is an alert people actually read.**

| Classification | Meaning | Handler action |
|---|---|---|
| `STAGE_NOW` | Stock is in the plant but not yet moved to the production supply area | Dispatch to line now |
| `TRUE_SHORTAGE` | Insufficient unrestricted stock to cover the requirement | Escalate / expedite / procure |

---

## Pipeline

Nine nodes, single linear flow.

```
Every 15 min (shift hours)
  → Get Open Orders       GET  /order/v1/orders/list
  → Split Orders          Code — filter RELEASED, flatten material object
  → Get Staging List      POST /staging/v2/staging/stagingRequests/query
  → Compute Shortfall     Code — stagingQuantity − receivedQuantity > 0
  → Get Inventory         POST /inventory/v2/inventories/query
  → Classify              Code (run once per item) — STAGE_NOW vs TRUE_SHORTAGE
  → Build Alert           Code — one HTML card, returns [] on clean shift
  → Create chat message   Microsoft Teams node
```

Three nodes call SAP Digital Manufacturing (orders, staging, inventory), four are small JavaScript Code nodes that do the logic, one is the schedule, and the last posts to Teams.

![Workflow overview](Images/ManoelCosta_0-1797525251600.png)

---

## APIs used

All three SAP Digital Manufacturing endpoints require OAuth 2.0 Client Credentials. Paginated results are returned under `content[]`.

| Node | Method | Endpoint |
|---|---|---|
| Get Open Orders | GET | `/order/v1/orders/list` |
| Get Staging List | POST | `/staging/v2/staging/stagingRequests/query` |
| Get Inventory | POST | `/inventory/v2/inventories/query` |

**Staging request body** (per order):
```json
{ "plant": "D100", "orders": ["1098394"] }
```

**Inventory request body** (per short material):
```json
{ "plant": "D100", "material": "S36984321" }
```

**Key field mapping:**

| Concept | Field | Source |
|---|---|---|
| Quantity requested to line | `stagingQuantity` | Staging API |
| Quantity already delivered | `receivedQuantity` | Staging API |
| On-hand stock value | `quantityOnHand.value` | Inventory API |
| Stock unit | `stagingUom` / `quantityOnHand.unitOfMeasure` | Staging / Inventory |
| Stageable status | `UNRESTRICTED` | Inventory API |

---

## Shortfall logic

```
shortfall        = stagingQuantity − receivedQuantity
availableInStock = sum(quantityOnHand.value) where status = UNRESTRICTED
classification   = availableInStock >= shortfall ? STAGE_NOW : TRUE_SHORTAGE
procurementGap   = TRUE_SHORTAGE ? shortfall − availableInStock : 0
```

---

## The alert card

The result is a quiet assistant that turns a potential line stoppage into a 30-minute-ahead heads-up. On a clean shift you never hear from it. On a bad one, the material handler gets a single Teams card that says exactly which orders are short, which just need staging, and which need procurement — and how much.

![Alert card preview](Images/ManoelCosta_4-1797525421798.png)

---

## Credentials

| System | n8n Credential Type | Grant / Scope |
|---|---|---|
| SAP Digital Manufacturing | Generic OAuth2 API | `client_credentials` — order:read, staging:read, inventory:read |
| Microsoft Teams | Microsoft Teams OAuth2 API | `Chat.ReadWrite` |

SAP Digital Manufacturing uses OAuth 2.0 client credentials. Rather than fetch a token by hand on every call, create one **Generic OAuth2 API** credential in n8n and reuse it on every SAP Digital Manufacturing HTTP node. n8n stores the token and refreshes it automatically.

---

## Setup

1. **Import** `DM - Material Shortage Early Warning.json` into n8n (Workflows → ⋯ → Import from File).
2. **SAP DM credential** — configure the Generic OAuth2 API credential with your SAP BTP client ID, secret, and token URL (`https://{auth-host}/oauth/token`).
3. **Teams credential** — configure the Microsoft Teams OAuth2 API credential with your Azure AD app registration (tenant ID, client ID, client secret).
4. **Get Open Orders node** — replace the hardcoded query parameters below with your values or n8n environment variables.
5. **Create chat message node** — replace the chat ID with your target Teams chat.
6. **Activate** the workflow.

> Execute each node once after import and read what comes back before activating. Every tenant is configured slightly differently, and that one habit keeps everything grounded in your actual data.

---

## Configuration — values to update before production

The following are hardcoded in the current workflow and must be updated for your environment:

| Parameter | Current value | Node | Recommended replacement |
|---|---|---|---|
| `plant` | `D100` | Get Open Orders | `$env.DM_PLANT` |
| `plannedStartDate` | `2026-09-01T09:53:03Z` | Get Open Orders | Dynamic expression from `$now` |
| `plannedCompletionDate` | `2026-11-01T09:53:03Z` | Get Open Orders | Dynamic expression from `$now` |
| `material` | `S18181234` | Get Open Orders | Remove to scan all materials, or `$env.DM_MATERIAL_FILTER` |
| Teams chat ID | `19:3beae3a7-...` | Create chat message | Your target chat ID |

> **Note:** the plant value is not stored in an environment variable. All downstream nodes derive it at runtime from `$('Get Open Orders').first().json.content[0].plant`. If the orders response is empty, all downstream nodes will fail.

---

## Known limitations

This is a proof of concept. The following are engineering gaps to address before production. See [`material-shortage-architecture-v0.docx`](material-shortage-architecture-v0.docx) §7 for detailed analysis and recommendations.

| Severity | Issue |
|---|---|
| **CRITICAL** | **Inventory double-counting** — each shortfall line is evaluated independently against the full unrestricted stock pool. When two orders compete for the same material, the same quantity is counted for both. |
| **CRITICAL** | **Unrestricted ≠ available** — the workflow sums all UNRESTRICTED stock but does not check reservations, PSA alignment, batch restrictions, material version matching, UoM conversion, or in-flight movements. |
| **IMPORTANT** | **Staging request status not filtered** — cancelled or completed requests are not excluded; they can generate false shortfall lines. |
| **IMPORTANT** | **No alert lifecycle** — the same notification fires every 15 minutes while a shortage persists. No distinction between new, still-open, escalated, resolved, or reappeared states. |
| **IMPORTANT** | **No pagination** — only the first page of results is read from each API. High-volume plants will miss orders, staging lines, or inventory records beyond the first page. |
| **IMPORTANT** | **No retry / timeout handling** — transient API failures produce empty responses that are indistinguishable from genuine zero-result responses. |

---

## Where to go next

The same pattern — schedule, read SAP Digital Manufacturing, compute, alert — opens up a whole family of supervisor automations: downtime escalation, order behind schedule, scrap threshold alarms, certification expiry, and end-of-shift reporting. Pick the one that hurts most on your floor and build it. You can reuse the OAuth credential and the Teams step as they are.

---

## Repository contents

| File | Description |
|---|---|
| `DM - Material Shortage Early Warning.json` | n8n workflow export — import directly into n8n |
| `material-shortage-architecture-v0.docx` | Full architecture documentation (v0) |
| `material-shortage-alert-preview.html` | Static preview of the Teams alert card |
| `Images/` | Workflow and alert screenshots |

---

## Architecture documentation

[`material-shortage-architecture-v0.docx`](material-shortage-architecture-v0.docx) covers:

- Executive summary and solution overview
- 9-node process map with decision logic and configuration notes
- Context data model — Order, StagingRequest, InventoryItem, ShortfallLine, Alert
- MCP tool design for all 5 pipeline stages
- Permission matrix — SAP Digital Manufacturing + Microsoft Teams OAuth2
- Known limitations and engineering gaps (§7)
