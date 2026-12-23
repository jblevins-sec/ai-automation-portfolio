# Project 02: Automated Nessus Vulnerability Triage & Change-Request Pipeline

## Business Problem
Security and infrastructure teams routinely receive high-volume Nessus vulnerability scans containing a mix of actively exploited perimeter risks, server patches requiring downtime, and routine workstation updates. Manually triaging findings, assigning asset owners, and writing change-control rollback plans slows remediation and increases audit risk.

## Solution Architecture
Built a governance-first, 3-way vulnerability triage and change-control pipeline in **Make.com** connected to a mock remediation tracker (**Google Sheets**):

`Google Sheets (Watch New Rows)` → `Make AI Toolkit (Risk & Change Control Brain)` → `Parse JSON` *(+ Error Handler)* → `3-Way Conditional Router`
* **Route 1 (`Emergency_CAB`):** Captures any finding classified as `Emergency` (CVSS ≥ 9.0 or actively exploited in the wild), drafts immediate containment and rollback steps, and flags `EMERGENCY CAB APPROVAL REQUIRED`.
* **Route 2 (`Scheduled_Maintenance`):** Captures non-emergency infrastructure findings where `requires_reboot = true`, assigns a `Weekend_AfterHours` maintenance window with verified backup/recovery steps, and flags `SCHEDULE AFTER-HOURS WINDOW`.
* **Route 3 (`Standard_Patch_Queue` — Fallback):** Captures routine endpoint/application updates requiring no reboot and queues them under `READY FOR PATCH CYCLE`.

## Governance, Safety & Fail-Safe Design
* **Mandatory Rollback Plans:** Structured JSON schema enforces an explicit rollback procedure (firewall config backup, Domain Controller system-state backup, or prior RMM installer retention) on every generated change ticket before human approval.
* **Mutual-Exclusion 3-Way Routing:** Route 2 pairs `risk_tier != Emergency` with `requires_reboot = true`, and Route 3 acts as the strict fallback—preventing duplicate tickets across queues and ensuring zero findings are dropped.
* **Parse Error Fail-Safe:** A dedicated error handler on `Parse JSON` routes any malformed LLM output directly to `Emergency_CAB` under `ERROR - MANUAL REVIEW` while preserving the raw AI response.

## Verification Results
| Finding ID | Asset | Input Signal | AI Classification | Reboot | Routed Queue |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VULN-201` | `FW-EDGE-01` | CVSS `9.8`, Exploited in Wild (`Yes`), external SSL VPN RCE | `Network_Firewall` / `Emergency` | `TRUE` | `Emergency_CAB` |
| `VULN-202` | `VM-CORE-DC02` | CVSS `7.8`, Kerberos privilege escalation on Domain Controller | `Identity_AD` / `High` | `TRUE` | `Scheduled_Maintenance` |
| `VULN-203` | `WS-BRANCH-044` | CVSS `5.3`, outdated Adobe Reader silent RMM update | `Endpoint_RMM` / `Medium` | `FALSE` | `Standard_Patch_Queue` |

## Artifacts Included
* `blueprint.json` — Exported Make.com scenario blueprint
* `make-canvas.png` — Live 3-finding execution run showing 3-way routing and dormant error handler
* `raw-nessus-findings.png`, `emergency-cab.png`, `scheduled-maintenance.png`, `standard-patch-queue.png` — Verified input/output tables
