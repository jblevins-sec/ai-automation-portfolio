# Project 02: Automated Nessus Vulnerability Triage & Change-Control Pipeline

## 1. Business Problem & Impact
Security and infrastructure teams routinely receive high-volume Nessus vulnerability scans containing a mix of actively exploited perimeter risks, server patches requiring downtime, and routine workstation updates. Manually triaging findings, assigning asset owners, and drafting change-control rollback plans slows remediation and creates compliance audit gaps—while blind auto-patching introduces unacceptable production risk. This pipeline automates risk routing and change-record drafting while enforcing **zero automated patching without human sign-off**.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A["New Nessus Finding Added<br/>(Google Sheets: Raw_Nessus_Findings)"] --> B["AI Risk & Change-Control Triage<br/>(Make AI Toolkit - Strict JSON)"]
    B --> C{"Valid JSON Output?"}
    C -- "No (Parse Error)" --> E["Fail-Safe Error Handler<br/>Preserve Raw Finding + Raw AI Output"]
    E --> F["Route to Emergency_CAB<br/>Status: ERROR - MANUAL REVIEW"]
    C -- "Yes" --> D{"Emergency Risk?<br/>(CVSS >= 9.0 or Exploited)"}
    D -- "Yes (Route 1)" --> G["Draft Immediate Containment<br/>+ Mandatory Rollback Plan"]
    G --> H["Route to Emergency_CAB<br/>Status: EMERGENCY CAB APPROVAL REQUIRED"]
    D -- "No" --> I{"Requires Reboot?"}
    I -- "Yes (Route 2)" --> J["Assign Weekend_AfterHours Window<br/>+ Backup & Rollback Plan"]
    J --> K["Route to Scheduled_Maintenance<br/>Status: SCHEDULE AFTER-HOURS WINDOW"]
    I -- "No (Route 3 - Fallback)" --> L["Attach Standard RMM Rollback Plan"]
    L --> M["Route to Standard_Patch_Queue<br/>Status: READY FOR PATCH CYCLE"]
```

### Routing Logic
* **Route 1 (`Emergency_CAB`):** Captures any finding classified as `Emergency` (CVSS ≥ 9.0 or actively exploited in the wild), drafts immediate containment and rollback steps, and flags `EMERGENCY CAB APPROVAL REQUIRED`.
* **Route 2 (`Scheduled_Maintenance`):** Captures non-emergency infrastructure findings where `requires_reboot = true`, assigns a `Weekend_AfterHours` maintenance window with verified backup/recovery steps, and flags `SCHEDULE AFTER-HOURS WINDOW`.
* **Route 3 (`Standard_Patch_Queue` — Mutual-Exclusion Fallback):** Captures routine endpoint/application updates requiring no reboot and queues them under `READY FOR PATCH CYCLE`.

## 3. Prerequisites & Least-Privilege Permissions
This workflow is strictly **triage-and-ticket only**. It holds zero administrative credentials or write permissions against firewalls, Domain Controllers, RMM tools, or endpoints.

| Component | Minimum Required Scope (Sandbox Lab) | Enterprise M365 Equivalent | Purpose |
| :--- | :--- | :--- | :--- |
| **Google Sheets (Trigger)** | Read-only access to `Raw_Nessus_Findings` tab | SharePoint / Dataverse (Read) | Ingests exported scan findings without altering source scan data |
| **Make AI Toolkit** | Scoped API key with token/rate limit | Power Automate + AI Builder / Copilot Studio (Entra ID auth) | Evaluates CVSS, exploit status, reboot impact, and outputs strict JSON |
| **Google Sheets (Output)** | Append-only access to the 3 change-control tabs | Teams Approvals + Dataverse / ITSM (Scoped Write) | Logs prioritized change tickets with mandatory rollback plans and no delete access |

## 4. Configuration & Safe Dry-Run Verification
Validate the 3-way router safely in a sandbox without touching live scan feeds or production ticketing queues:
1. **Import Blueprint:** Upload `blueprint.json` into a non-production Make.com sandbox scenario.
2. **Keep Scheduling OFF:** Leave the scenario schedule toggle **Off** during validation.
3. **Set Execution Throttle:** Set the trigger module's `Limit` to `3` rows per run.
4. **Load Synthetic Test Data:** Insert the three sample findings (`VULN-201`, `VULN-202`, `VULN-203`) into `Raw_Nessus_Findings`.
5. **Run Once Manually:** Right-click the trigger, pick **Choose where to start**, select your test batch, and click **Run once**.
6. **Verify Outputs:** Confirm each finding lands in its exact target queue (`Emergency_CAB`, `Scheduled_Maintenance`, and `Standard_Patch_Queue`) with a populated rollback plan and zero cross-queue duplicates.

### Sanitized Sample Input (Nessus Finding)
```json
{
  "finding_id": "VULN-201",
  "asset_hostname": "FW-EDGE-01",
  "cvss_score": 9.8,
  "exploited_in_wild": true,
  "summary": "External SSL VPN remote code execution vulnerability on perimeter firewall"
}
```

### Sanitized Sample Output (Change-Control Ticket)
```json
{
  "finding_id": "VULN-201",
  "asset_hostname": "FW-EDGE-01",
  "owner_team": "Network_Firewall",
  "risk_tier": "Emergency",
  "requires_reboot": true,
  "maintenance_window": "Immediate_Emergency_CAB",
  "approval_status": "EMERGENCY CAB APPROVAL REQUIRED",
  "remediation_steps": [
    "Restrict external SSL VPN management exposure and apply vendor emergency hotfix after CAB sign-off.",
    "Verify VPN tunnel health and authentication logs post-reboot."
  ],
  "mandatory_rollback_plan": "Export and verify encrypted firewall configuration backup prior to patching; restore previous firmware image and saved config if VPN tunnels fail validation.",
  "audit_timestamp_utc": "2026-12-29T18:00:00Z"
}
```

## 5. Governance, Auditability & Rollback Steps
* **Zero Auto-Patching (Human-in-the-Loop Gate):** Every change record stops at an explicit human approval status (`EMERGENCY CAB APPROVAL REQUIRED`, `SCHEDULE AFTER-HOURS WINDOW`, or `READY FOR PATCH CYCLE`) before any remediation begins.
* **Mandatory Rollback Plans:** Strict JSON schema enforcement requires a tailored rollback procedure (firewall config backup, Domain Controller system-state backup, or prior RMM installer retention) on every generated change ticket.
* **Mutual-Exclusion 3-Way Routing:** Route 2 pairs `risk_tier != Emergency` with `requires_reboot = true`, and Route 3 acts as the strict fallback—preventing duplicate tickets across queues and ensuring zero findings are dropped.
* **Parse Error Fail-Safe:** A dedicated error handler on `Parse JSON` routes any malformed AI output directly to `Emergency_CAB` under `ERROR - MANUAL REVIEW` while preserving the raw finding and raw AI response.
* **Timestamped Audit Trail:** Make.com execution history plus append-only rows in the destination sheets maintain an immutable record of every triaged finding for compliance reviews.

### Pipeline Rollback Procedure
1. **Halt Execution:** Toggle the Make.com scenario schedule switch to **Off** immediately.
2. **Audit Run History:** Open the scenario **History** tab to confirm the last clean execution and inspect any failed bundles.
3. **Rewind Pointer:** Right-click the Google Sheets trigger and reset **Choose where to start** to the row right after the last verified finding.
4. **Isolate & Resume Manual Triage:** Mark any erroneous test rows in the destination tabs as `VOID - TEST` (never silently delete audit rows) and revert to manual Nessus CSV review until the fix passes a single-row dry run.

## 6. Verification Results & Artifacts Included

| Finding ID | Asset | Input Signal | AI Classification | Reboot | Routed Queue |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VULN-201` | `FW-EDGE-01` | CVSS `9.8`, Exploited in Wild (`Yes`), external SSL VPN RCE | `Network_Firewall` / `Emergency` | `TRUE` | `Emergency_CAB` |
| `VULN-202` | `VM-CORE-DC02` | CVSS `7.8`, Kerberos privilege escalation on Domain Controller | `Identity_AD` / `High` | `TRUE` | `Scheduled_Maintenance` |
| `VULN-203` | `WS-BRANCH-044` | CVSS `5.3`, outdated Adobe Reader silent RMM update | `Endpoint_RMM` / `Medium` | `FALSE` | `Standard_Patch_Queue` |

* `blueprint.json` — Exported Make.com scenario blueprint
* `make-canvas.png` — Live 3-finding execution run showing 3-way routing and dormant error handler
* `raw-nessus-findings.png`, `emergency-cab.png`, `scheduled-maintenance.png`, `standard-patch-queue.png` — Verified input/output tables
