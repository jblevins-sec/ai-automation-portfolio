# Project 03: Make JSON Data-Parsing Workflow

## 1. Business Problem & Impact
Internal IT monitoring tools, RMM platforms, and security appliances constantly emit webhook alerts in JSON format. When downstream automations blindly accept incoming payloads without syntax checks, schema validation, or duplicate detection, a single malformed alert or retried webhook can crash the workflow, pollute tracking databases, or generate noisy duplicate incidents. This pipeline enforces strict JSON schema validation, idempotent deduplication, and Dead-Letter Queue (DLQ) quarantine while returning deterministic HTTP status codes (`200`, `400`, `422`) to the calling system.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A["HTTP POST Webhook Trigger<br/>(Custom Webhook - JSON Pass-Through)"] --> B["Parse JSON<br/>(Strict Event Data Structure)"]
    B -- "Parse Error (Malformed Syntax)" --> C["Error Handler: Quarantine Raw Payload<br/>(Google Sheets: Dead_Letter_Queue)"]
    C --> D["Return HTTP 400 JSON<br/>Status: QUARANTINED - 400 + Skip"]
    B -- "Valid JSON Syntax" --> E["Search Validated_Events by event_id<br/>(Google Sheets + Array Aggregator)"]
    E --> F{"3-Way Mutual-Exclusion Router"}
    F -- "Route 1: Missing Fields or<br/>Invalid Severity Enum" --> G["Log to Dead_Letter_Queue<br/>Status: QUARANTINED - 422"]
    G --> H["Return HTTP 422 JSON<br/>Status: rejected"]
    F -- "Route 2: Valid Schema AND<br/>event_id Already Exists" --> I["Log Replay to Dead_Letter_Queue<br/>Status: IGNORED - DUPLICATE"]
    I --> J["Return HTTP 200 JSON<br/>Status: duplicate_ignored"]
    F -- "Route 3 (Fallback):<br/>Valid New Event" --> K["Append to Validated_Events<br/>Status: VALIDATED"]
    K --> L["Return HTTP 200 JSON<br/>Status: accepted"]
```

### Routing Logic
* **Parse Error Handler (`Dead_Letter_Queue` — `HTTP 400`):** Catches syntactically broken JSON payloads inside `Parse JSON`, preserves the raw payload under `MALFORMED_JSON_SYNTAX` (`QUARANTINED - 400`), returns `HTTP 400`, and executes `Skip` so the scenario never halts.
* **Route 1 (`Dead_Letter_Queue` — `HTTP 422`):** Catches valid JSON missing any required field (`event_id`, `source_system`, `event_type`, `asset_or_user`, `severity`, `summary`) or failing the severity allowlist regex (`^(Critical|High|Medium|Low)$`), quarantines it under `SCHEMA_VALIDATION_FAILED`, and returns `HTTP 422`.
* **Route 2 (`Dead_Letter_Queue` — `HTTP 200` Idempotent Replay):** Fires when the schema is valid and `Array aggregator` returns an existing `event_id` from `Validated_Events`, preventing duplicate writes while acknowledging the retry with `HTTP 200` (`duplicate_ignored`).
* **Route 3 (`Validated_Events` — Mutual-Exclusion Fallback, `HTTP 200`):** Writes verified, unique events to `Validated_Events` under `VALIDATED` and returns `HTTP 200` (`accepted`).

## 3. Prerequisites & Least-Privilege Permissions
All connections run inside an isolated sandbox using synthetic event payloads with zero access to live RMM, firewall, or identity systems.

| Component | Minimum Required Scope (Sandbox Lab) | Enterprise M365 Equivalent | Purpose |
| :--- | :--- | :--- | :--- |
| **Make Custom Webhook** | Scoped webhook endpoint with JSON pass-through enabled | Power Automate HTTP Trigger / Azure API Management (Entra ID / OAuth) | Receives incoming event JSON payloads and returns synchronous HTTP responses |
| **Google Sheets (Lookup)** | Read-only search access to `Validated_Events` tab | Dataverse / SharePoint List (Scoped Read) | Checks `event_id` before writing to enforce idempotency |
| **Google Sheets (Output)** | Append-only access to `Validated_Events` & `Dead_Letter_Queue` | Dataverse / Azure Table Storage (Append-Only Write) | Records validated events and quarantined failures without delete permissions |

## 4. Configuration & Safe Dry-Run Verification
Validate all four branches safely in a sandbox without connecting live production alert feeds:
1. **Create Sandbox Sheet:** Create `03_Make_JSON_Webhook_Pipeline` with two tabs: `Validated_Events` (`event_id`, `received_at_utc`, `source_system`, `event_type`, `asset_or_user`, `severity`, `summary`, `status`) and `Dead_Letter_Queue` (`received_at_utc`, `failure_reason`, `event_id_if_present`, `raw_payload`, `status`).
2. **Import Blueprint:** Upload `blueprint.json` into a non-production Make.com scenario and bind a new Custom Webhook with **JSON pass-through = Yes**.
3. **Activate Only for Testing:** Confirm both tabs contain only Row 1 headers, toggle the scenario **Active** only for the duration of the test suite, and switch it back to **Inactive** immediately afterward.
4. **Execute Sanitized 4-Case PowerShell Suite:** Replace `YOUR_SANDBOX_WEBHOOK_URL` with your private test endpoint and run each test in sequence:

```powershell
$WebhookUrl = "[https://hook.us2.make.com/YOUR_SANDBOX_WEBHOOK_URL](https://hook.us2.make.com/YOUR_SANDBOX_WEBHOOK_URL)"

# Test 1: Valid New Event (Expected: HTTP 200 accepted -> Validated_Events)
Invoke-RestMethod -Uri $WebhookUrl -Method Post -ContentType "application/json" -Body '{"event_id":"EVT-2026-1001","source_system":"NinjaOne_RMM","event_type":"Endpoint_Alert","asset_or_user":"WS-BRANCH-044","severity":"High","summary":"BitLocker recovery service stopped unexpectedly"}'

Start-Sleep -Seconds 3

# Test 2: Duplicate Replay (Expected: HTTP 200 duplicate_ignored -> Dead_Letter_Queue)
Invoke-RestMethod -Uri $WebhookUrl -Method Post -ContentType "application/json" -Body '{"event_id":"EVT-2026-1001","source_system":"NinjaOne_RMM","event_type":"Endpoint_Alert","asset_or_user":"WS-BRANCH-044","severity":"High","summary":"BitLocker recovery service stopped unexpectedly"}'

# Test 3: Schema Validation Failure (Expected: HTTP 422 rejected -> Dead_Letter_Queue)
Invoke-RestMethod -Uri $WebhookUrl -Method Post -ContentType "application/json" -Body '{"event_id":"EVT-2026-1002","source_system":"Cisco_FMC","event_type":"Firewall_Alert","severity":"Urgent","summary":"Invalid severity enum and missing asset_or_user"}'

# Test 4: Malformed JSON Syntax (text/plain exercises in-pipeline Parse JSON error handler -> HTTP 400)
Invoke-RestMethod -Uri $WebhookUrl -Method Post -ContentType "text/plain" -Body '{"event_id":"EVT-2026-1003","source_system":"Duo_MFA","severity":"Critical", BROKEN_JSON'
```

### Sanitized Sample Input & HTTP Response Payloads

**Valid Input Payload:**
```json
{
  "event_id": "EVT-2026-1001",
  "source_system": "NinjaOne_RMM",
  "event_type": "Endpoint_Alert",
  "asset_or_user": "WS-BRANCH-044",
  "severity": "High",
  "summary": "BitLocker recovery service stopped unexpectedly"
}
```

**Expected Synchronous HTTP Responses:**
```json
{"status":"accepted","http_code":200,"event_id":"EVT-2026-1001","message":"Event validated and written to Validated_Events."}
```
```json
{"status":"duplicate_ignored","http_code":200,"event_id":"EVT-2026-1001","message":"Event already processed. Logged to Dead_Letter_Queue and skipped."}
```
```json
{"status":"rejected","http_code":422,"event_id":"EVT-2026-1002","error":"Schema validation failed. Required fields missing or invalid severity."}
```
```json
{"status":"rejected","http_code":400,"error":"Malformed JSON syntax. Quarantined to Dead_Letter_Queue."}
```

## 5. Governance, Error Handling & Rollback Steps
* **Defense-in-Depth Syntax Handling:** Malformed payloads sent with `Content-Type: application/json` are rejected immediately at the Make.com gateway edge, while raw/mis-typed payloads (`text/plain`) are caught inside `Parse JSON`, quarantined to `Dead_Letter_Queue` with raw content preserved, and terminated cleanly with `HTTP 400` + `Skip`.
* **Deterministic Idempotency:** Because Make.com's `Array aggregator` returns a 1-item empty placeholder when `Search Rows` matches zero rows, Route 2 evaluates `Array[]: event_id (A) Exists` rather than array length—guaranteeing accurate duplicate detection on both empty and populated tables.
* **Mutual-Exclusion 3-Way Routing:** Every valid-syntax event matches exactly one branch, preventing cross-queue duplication and silent drops.
* **Auditability & Zero Secrets in Source Control:** Every accepted, duplicated, or rejected event receives a UTC timestamp in append-only tabs; live webhook URLs and OAuth tokens are excluded from `blueprint.json` and screenshots.

### Pipeline Rollback Procedure
1. **Halt Ingestion:** Toggle the Make.com scenario switch to **Inactive** immediately (and disable or rotate the webhook URL if unauthorized traffic is suspected).
2. **Audit Execution History:** Open the scenario **History** tab to confirm the last verified `event_id` and inspect any failed or unexpected bundles.
3. **Quarantine & Preserve Audit Rows:** Review `Dead_Letter_Queue` for affected raw payloads; mark any erroneous rows in `Validated_Events` as `VOID - ROLLBACK` rather than silently deleting audit records.
4. **Validate Before Re-Enabling:** Re-test any filter or schema change with a single synthetic `Run once` payload before toggling the scenario back to **Active**.

## 6. Verification Results & Artifacts Included

| Test | Event ID | Test Condition | HTTP Status | JSON `status` | Destination Tab & Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Test 1** | `EVT-2026-1001` | Valid `NinjaOne_RMM` endpoint alert (`WS-BRANCH-044`, `High`) | `200` | `accepted` | `Validated_Events` (`VALIDATED`) |
| **Test 2** | `EVT-2026-1001` | Exact duplicate replay of Test 1 | `200` | `duplicate_ignored` | `Dead_Letter_Queue` (`IGNORED - DUPLICATE`) |
| **Test 3** | `EVT-2026-1002` | Missing `asset_or_user` + invalid severity (`Urgent`) | `422` | `rejected` | `Dead_Letter_Queue` (`QUARANTINED - 422`) |
| **Test 4** | `EVT-2026-1003` | Broken JSON syntax (`text/plain` to trigger `Parse JSON` handler) | `400` | `rejected` | `Dead_Letter_Queue` (`QUARANTINED - 400`) |

* `blueprint.json` — Sanitized Make.com scenario blueprint export
* `make-canvas.png` — Complete scenario layout showing `Parse JSON` error handler (`400` + `Skip`), duplicate-check aggregator, and 3-way router
* `validated-events.png` — Verified `Validated_Events` output table (`EVT-2026-1001`)
* `dead-letter-queue.png` — Verified `Dead_Letter_Queue` audit log (`IGNORED - DUPLICATE`, `QUARANTINED - 422`, `QUARANTINED - 400`)
