# Project 01: Autonomous Internal IT Ticket Triage & Escalation Agent

## 1. Business Problem & Impact
Small internal IT teams spend hours manually reading, categorizing, and prioritizing incoming support tickets—creating a real risk that high-severity security incidents (phishing, MFA tampering, or core financial portal compromises) sit behind routine hardware requests. This pipeline automates initial triage and runbook drafting while enforcing a strict human-in-the-loop approval gate before any high-risk or privileged action is taken.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A["New Ticket Added<br/>(Google Sheets: Incoming_Tickets)"] --> B["AI Triage & Classification<br/>(Make AI Toolkit - Strict JSON)"]
    B --> C{"Valid JSON Output?"}
    C -- "No (Parse Error)" --> E["Fail-Safe Error Handler<br/>Capture Raw Ticket + Raw AI Output"]
    E --> F["Route to P1_Escalations<br/>Status: ERROR - MANUAL REVIEW"]
    C -- "Yes" --> D{"P1 Incident OR<br/>Needs Human Approval?"}
    D -- "Yes (Route 1)" --> G["Attach 3-Step Containment Runbook"]
    G --> H["Route to P1_Escalations<br/>Status: AWAITING ADMIN APPROVAL"]
    D -- "No (Route 2 - Fallback)" --> I["Attach 3-Step Tech Checklist"]
    I --> J["Route to Standard_Queue<br/>Status: READY FOR TECH"]
```

### Routing Logic
* **Route 1 (`P1_Escalations`):** Captures any `P1` incident or request requiring elevated privileges (`needs_human_approval = true`), attaches a 3-step containment runbook, and holds the ticket in `AWAITING ADMIN APPROVAL`.
* **Route 2 (`Standard_Queue` — Mutual-Exclusion Fallback):** Captures standard `P2–P4` requests with a 3-step technician troubleshooting checklist and marks them `READY FOR TECH`.

## 3. Prerequisites & Least-Privilege Permissions
All connections follow least-privilege boundaries using an isolated sandbox account and synthetic data.

| Component | Minimum Required Scope (Sandbox Lab) | Enterprise M365 Equivalent | Purpose |
| :--- | :--- | :--- | :--- |
| **Google Sheets (Trigger)** | Read-only access to `Incoming_Tickets` tab | SharePoint List / Dataverse (Read) | Detects new incoming support tickets without modifying source rows |
| **Make AI Toolkit** | Scoped API key with token/rate limit | Copilot Studio / Azure OpenAI (Entra ID user-context auth) | Classifies severity and outputs structured JSON |
| **Google Sheets (Output)** | Append-only access to `P1_Escalations` & `Standard_Queue` | Dataverse / Teams Approvals (Scoped Write) | Writes triaged tickets and runbooks without delete permissions |

## 4. Configuration & Safe Dry-Run Verification
Follow these steps to validate the workflow safely without touching live tickets or users:
1. **Import Blueprint:** Upload `blueprint.json` into a non-production Make.com sandbox scenario.
2. **Keep Scheduling OFF:** Leave the scenario schedule toggle **Off** so it cannot poll automatically during testing.
3. **Set Execution Throttle:** Set the trigger module's `Limit` to `1` or `2` rows per run.
4. **Load Synthetic Test Data:** Add one simulated security incident (`INC-1001`) and one routine hardware ticket (`INC-1002`) into `Incoming_Tickets`.
5. **Run Once Manually:** Right-click the trigger, choose **Choose where to start**, select your test row, and click **Run once**.
6. **Verify Outputs:** Confirm `INC-1001` lands in `P1_Escalations` (`AWAITING ADMIN APPROVAL`), `INC-1002` lands in `Standard_Queue` (`READY FOR TECH`), and neither row is duplicated.

### Expected AI JSON Output Schema (Sanitized Example)
```json
{
  "ticket_id": "INC-1001",
  "category": "Security",
  "priority": "P1",
  "needs_human_approval": true,
  "recommended_steps": [
    "Revoke active M365 sessions and require password reset via verified out-of-band callback.",
    "Audit Duo MFA device enrollment logs for unauthorized additions.",
    "Review unknown-IP login attempts on the core financial portal and block source IP."
  ]
}
```

## 5. Governance, Error Handling & Rollback Steps
* **Human-in-the-Loop Gate:** Suspected account compromises, MFA/password resets, or core-system access requests are never executed automatically—they stop in `AWAITING ADMIN APPROVAL`.
* **Zero Silent Drops (Parse Error Handler):** If the AI returns malformed JSON, a dedicated error handler on `Parse JSON` routes the raw ticket plus raw AI output directly to `P1_Escalations` under `ERROR - MANUAL REVIEW`.
* **Mutual-Exclusion Routing:** Route 2 acts strictly as a fallback filter so tickets cannot be duplicated across queues or dropped.
* **Audit Trail:** Every run logs timestamped execution history inside Make.com alongside append-only rows in the destination queues.

### Rollback Procedure
1. **Halt Execution:** Toggle the Make.com scenario scheduling switch to **Off** immediately.
2. **Inspect & Isolate:** Review the scenario's **History** tab to identify the last known-good execution timestamp and any failed bundles.
3. **Rewind Pointer:** Right-click the Google Sheets trigger and reset **Choose where to start** to the row immediately following the last verified ticket.
4. **Clean Up & Resume Manual Triage:** Flag or archive any malformed test rows in `P1_Escalations` / `Standard_Queue` and handle incoming tickets manually until the fix is validated via a single-row dry run.

## 6. Verification Results & Artifacts Included

| Ticket ID | Input Scenario | AI Classification | Approval Gate | Routed Queue |
| :--- | :--- | :--- | :--- | :--- |
| `INC-1001` | Duo MFA phishing link + M365 lockout + unknown-IP core financial portal login attempt | `Security` / `P1` | `TRUE` | `P1_Escalations` (`AWAITING ADMIN APPROVAL`) |
| `INC-1002` | Blurry second monitor on desk docking station after reboot | `Endpoint` / `P3` | `FALSE` | `Standard_Queue` (`READY FOR TECH`) |

* `blueprint.json` — Exported Make.com scenario blueprint
* `make-canvas.png` — Live execution run showing dual routing and dormant error handler
* `incoming-tickets.png`, `p1-escalations.png`, `standard-queue.png` — Verified input/output queues
