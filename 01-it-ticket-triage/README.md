# Project 01: Autonomous Internal IT Ticket Triage & Escalation Agent

## Business Problem
Small internal IT teams spend hours manually reading, categorizing, and prioritizing incoming support tickets—creating risk that high-severity security incidents (phishing, MFA tampering, core financial portal compromises) sit behind routine hardware tickets.

## Solution Architecture
Built a zero-code, governance-first AI triage pipeline in **Make.com** connected to a mock ITSM queue (**Google Sheets**):

`Google Sheets (Watch New Rows)` → `Make AI Toolkit (Structured JSON Triage)` → `Parse JSON` *(+ Error Handler)* → `Conditional Router`
* **Route 1 (`P1_Escalations`):** Captures any `P1` incident or request requiring elevated privileges (`needs_human_approval = true`), attaches a 3-step containment runbook, and holds the ticket in `AWAITING ADMIN APPROVAL`.
* **Route 2 (`Standard_Queue` — Fallback):** Captures standard `P2–P4` requests with a 3-step technician troubleshooting checklist and marks them `READY FOR TECH`.

## Governance, Safety & Fail-Safe Design
* **Human-in-the-Loop Gate:** Any suspected account compromise, MFA/password reset, or core-system access request is flagged for manual admin approval rather than automated execution.
* **Mutual-Exclusion Routing:** Uses a strict fallback filter on Route 2 so no ticket is ever duplicated across queues or silently dropped.
* **Parse Error Handler:** If the LLM returns malformed JSON, a dedicated error handler on `Parse JSON` routes the raw ticket + raw AI response straight to `P1_Escalations` under `ERROR - MANUAL REVIEW` so zero incidents are lost.
* **Rollback / Testing Controls:** Scenario scheduling remains off during validation; test runs execute manually with `Limit` throttles and rewindable row pointers.

## Verification Results
| Ticket ID | Input Scenario | AI Classification | Approval Gate | Routed Queue |
| :--- | :--- | :--- | :--- | :--- |
| `INC-1001` | Duo MFA phishing link + M365 lockout + unknown-IP FIS portal login attempt | `Security` / `P1` | `TRUE` | `P1_Escalations` (`AWAITING ADMIN APPROVAL`) |
| `INC-1002` | Blurry second monitor on desk docking station after reboot | `Endpoint` / `P3` | `FALSE` | `Standard_Queue` (`READY FOR TECH`) |

## Artifacts Included
* `blueprint.json` — Exported Make.com scenario blueprint
* `make-canvas.png` — Live execution run showing dual routing and dormant error handler
* `incoming-tickets.png`, `p1-escalations.png`, `standard-queue.png` — Verified input/output queues
